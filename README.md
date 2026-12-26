# redpost-mcp

RedPost 주문을 AI 에이전트에서 등록·조회·변경·취소하는 MCP 연결.

서버 구현은 RedPost backend 안에 있고 이 폴더는 **Claude Code 플러그인 형식의 연결 설정만**
담는다. **연결의 본체는 MCP 서버 하나**(Streamable HTTP + `Authorization: Bearer`)이므로
Claude Code 가 아니어도 MCP 를 지원하는 도구면 무엇이든 붙는다 — 아래 "다른 도구에서 쓰기".

> 이 폴더는 RedPost 저장소의 `plugins/redpost-mcp` 가 정본이고,
> 배포용 공개 저장소 <https://github.com/rhji0202/redpost-plugin> 로 미러된다.
> **편집은 정본에서** 하고 `node scripts/publish-plugin.mjs` 로 반영한다.
> 사내 명세는 `docs/specs/10-channel-3pl.md` §4.7 · `docs/decisions/mcp-order-registration.md`.

## 도구 (12종)

| 도구 | 하는 일 | 필요 권한 |
|---|---|---|
| `get_order_options` | 물류센터 목록. `warehouse` 를 주면 그 센터에서 **유효한** 물류방식·부가서비스까지 | `catalog:read` |
| `create_order` | 주문 등록. 재고 출고 상품은 `{stock_no, quantity}` 만 보낸다 | `order:write` |
| `get_order` · `list_orders` | 주문 단건·목록 조회 — **배송현황과 같은 묶음**(상품·중국송장·실사이미지·한국 운송장·BL번호·금액·청구비용·수취인·부가서비스·검수결과) | `order:read` |
| `cancel_order` | 견적(`quote`) 단계 주문 취소 | `order:cancel` |
| `get_inventory` | 보유 재고 조회(가용 수량 1 이상만). 출고에 쓸 `stock_no`·`warehouse` 와 고객 바코드(`product_barcode`)·색상·사이즈(`color_ko`·`color_cn`·`size_ko`·`size_cn`)를 준다 — 값이 없으면 `null` | `inventory:read` |
| `list_addresses` | 저장된 수취인(주소록) 조회. 기본 배송지가 맨 앞 | `address:read` |
| `list_coupang_centers` | 쿠팡 입고센터 조회. `center_name` 을 국내 쿠팡출고 주문의 `coupang_center` 에 넣는다 | `catalog:read` |
| `update_cj_waybills` · `update_shipment_numbers` · `update_milkrun_waybills` | 박스별 고객 CJ 송장 · 쿠팡 쉽먼트 번호 · 밀크런 송장을 넣거나 바꾼다(빈 문자열이면 지운다). 출고완료 뒤에는 바꿀 수 없다 | `order:write` |
| `change_scheduled_outbound_date` | 지정일출고 주문의 출고예정일 변경(포장 시작 전) | `order:write` |

**권한이 없는 도구는 목록에 아예 나타나지 않는다** — 서버가 키 스코프로 `tools/list` 를 거른다.
도구가 보이지 않으면 키 권한을 먼저 확인한다.

`create_order` 의 `warehouse` 는 **서버가 도구 목록을 줄 때마다 실제 물류센터로 enum 을 채운다.**
관리자가 센터를 추가·삭제하면 재설치 없이 반영된다. 물류방식·부가서비스는 센터마다 다르므로
`get_order_options` 로 먼저 확인한다.

`order_type` 은 `buying`(구매대행)·`shipping`(배송대행)·`import`(수입대행)·`payment`(결제대행)
중 하나이고 생략하면 `buying` 이다. `outbound_method` 가 `ADDRESS_BOOK` 이면 `receiver` 가
필요하다 — `list_addresses` 값으로 채운다. 보유 재고를 주문에 쓰려면 `item_code` 가 필요하다.

**재시도가 주문을 두 번 만들지 않는다.** 어댑터가 도구 호출마다 멱등키를 만들어 붙인다 —
호출자는 이 값을 보지도, 지정하지도 못한다.

## 설치

### 1. API 키 발급

RedPost 관리자에게 요청한다. 권한은 **쓰려는 도구에 맞춰** 요청한다(위 표) — 주문을 등록하려면
최소 `catalog:read` + `order:write` 이고, 조회·취소·재고·주소록은 각 권한을 함께 받아야 한다.

### 2. 플러그인 등록 (키를 함께 넣는다)

```bash
claude plugin marketplace add https://github.com/rhji0202/redpost-plugin.git --scope user
claude plugin install redpost-mcp@redpost --scope user \
  --config base_url=https://<API 호스트> \
  --config api_key=rk_live_...
```

`--scope user` 면 모든 프로젝트에서 쓸 수 있다(둘 다 기본값이 `user` 지만 명시해 둔다).
`--scope project` 는 저장소에 선언이 커밋되므로 **쓰지 않는다** — 팀원마다 API 주소가 다르고,
`claude mcp add --scope project` 는 **키까지** 커밋된다.

**키는 `userConfig.api_key`(sensitive)로 받는다.** 환경변수를 쓰지 않는 이유:

- 환경변수는 **별개 단계라 건너뛸 수 있다.** 그러면 `Bearer` 가 빈 값으로 나가고 서버는 정상적으로
  401 을 돌려주는데, 화면에는 "인증 실패"로만 보여 **키가 없다는 사실이 드러나지 않는다**(실측).
- `sensitive: true` 값은 `~/.claude/.credentials.json`(자격증명 저장소)에 들어가고
  `settings.json` 에는 `base_url` 만 남는다 — 평문 노출면이 오히려 줄어든다.

> `--config` 로 넘긴 키는 **셸 기록에 남는다.** 그게 문제면 `--config` 없이 설치한 뒤
> `/plugin configure redpost-mcp@redpost` 로 가려서 입력한다.

활성화할 때 **RedPost API 주소**를 묻는다. 스킴+호스트까지만 넣는다 — `/mcp` 는 자동으로 붙는다.

| 환경 | 값 |
|---|---|
| 로컬 | `http://localhost:8080` |
| QA/운영 | 배포 도메인 |

개발 중에는 등록 없이 세션 단위로 쓸 수도 있다:

```bash
claude --plugin-dir <이 폴더>
```

## 다른 도구에서 쓰기

플러그인 형식은 도구마다 달라서 이 폴더는 **Claude Code 전용**이다. 다른 도구는 MCP 서버를
직접 등록한다 — 값은 같고 적는 문법만 다르다.

| 항목 | 값 |
|---|---|
| 서버 주소 | `<API 호스트>/mcp` |
| 전송 방식 | Streamable HTTP |
| 인증 헤더 | `Authorization: Bearer rk_live_...` |

| 도구 | 등록 방법 |
|---|---|
| **Claude Code** | 위 플러그인(권장) 또는 `claude mcp add --transport http redpost <MCP주소> --scope user --header "Authorization: Bearer <키>"` |
| **Codex CLI** | `codex mcp add redpost --url <MCP주소> --bearer-token-env-var REDPOST_API_KEY` — 키를 **환경변수 이름으로** 받는다(그 변수가 없으면 연결되지 않는다) |
| **Hermes Agent** | `~/.hermes/config.yaml` 의 `mcp_servers.redpost` 에 `url` + `headers.Authorization`. `${VAR}` 확장을 지원하므로 키는 `~/.hermes/.env` 에 두고, 고친 뒤 `/reload-mcp` |
| **OpenClaw** | `openclaw mcp set redpost '{"url":"<MCP주소>","transport":"streamable-http","headers":{"Authorization":"Bearer <키>"}}'` — **`transport` 를 빼면 SSE 로 붙어 실패**하고, 헤더에서 환경변수를 확장하지 않아 키를 그대로 적어야 한다 |
| Claude Desktop · Cursor 등 | 설정 파일의 MCP 서버 목록에 `url` + `headers` (도구에 따라 최상위 키가 `mcpServers`/`servers`, URL 키가 `url`/`httpUrl`) |

**고객에게는 이 표를 직접 주지 않는다.** 관리자 화면의 *설치안내 공유링크* 가 고객의 키와 실제
API 주소를 넣은 안내문을 만들어 준다 — 도구별 절의 정본은 `web/lib/mcpClients.ts` 이고, 도구를
늘리려면 그 배열에 항목 하나를 더한다.

## 서버 쪽 준비

`/mcp` 를 열려면 backend 에 MCP 설정이 켜져 있어야 한다. 정본은 사내 명세
`docs/specs/10-channel-3pl.md` §4.7 **운영 설정** 표다.

## 알아둘 것

- **금액을 알려주지 않는다.** 부가서비스 단가는 등급·수량에 따라 달라져 목록 시점에 확정할 수 없다.
  금액의 정본은 견적·청구다.
- **1688 결제는 하지 않는다.** 배송대행·결제대행에서 `alibaba_order_mode` 를 `RP_CREATE` 로 보내면
  고객의 1688 계정에 **미결제 주문**을 만들고 결제 주소(`alipay_url`)를 돌려준다. 결제는 고객이 한다.
- **배송대행·결제대행을 오더번호도 `RP_CREATE` 도 없이 등록하면** 1688 주문이 연결되지 않은 주문서만
  남는다 — 단가·송장 동기화·취소가 동작하지 않는다.
- 키가 유출되면 관리자에게 **폐기**를 요청한다. 그 키로 들어온 주문은 관리자가 추적할 수 있다.
