# redpost-mcp

RedPost 주문을 Claude Code 안에서 등록·조회·취소하는 MCP 플러그인.

서버 구현은 RedPost backend 안에 있고 이 플러그인은 **연결 설정만** 담는다.

> 이 폴더는 RedPost 저장소의 `plugins/redpost-mcp` 가 정본이고,
> 배포용 공개 저장소 <https://github.com/rhji0202/redpost-plugin> 로 미러된다.
> **편집은 정본에서** 하고 `node scripts/publish-plugin.mjs` 로 반영한다.
> 사내 명세는 `docs/specs/10-channel-3pl.md` §4.7 · `docs/decisions/mcp-order-registration.md`.

## 도구 (7종)

| 도구 | 하는 일 | 필요 권한 |
|---|---|---|
| `get_order_options` | 물류센터 목록. `warehouse` 를 주면 그 센터에서 **유효한** 물류방식·부가서비스까지 | `catalog:read` |
| `create_order` | 주문 등록 | `order:write` |
| `get_order` · `list_orders` | 주문 단건·목록 조회 | `order:read` |
| `cancel_order` | 견적(`quote`) 단계 주문 취소 | `order:cancel` |
| `get_inventory` | 보유 재고 조회(가용 수량 1 이상만) | `inventory:read` |
| `list_addresses` | 저장된 수취인(주소록) 조회. 기본 배송지가 맨 앞 | `address:read` |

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

## 서버 쪽 준비

`/mcp` 를 열려면 backend 에 MCP 설정이 켜져 있어야 한다. 정본은 사내 명세
`docs/specs/10-channel-3pl.md` §4.7 **운영 설정** 표다.

## 알아둘 것

- **금액을 알려주지 않는다.** 부가서비스 단가는 등급·수량에 따라 달라져 목록 시점에 확정할 수 없다.
  금액의 정본은 견적·청구다.
- **1688 에 실제 발주하지 않는다.** 구조적으로 막혀 있다.
- **배송대행·결제대행으로 등록하면** 우리가 발주하지 않으므로 오더번호 없는 주문서만 남는다 —
  단가·송장 동기화·취소가 동작하지 않는다.
- 키가 유출되면 관리자에게 **폐기**를 요청한다. 그 키로 들어온 주문은 관리자가 추적할 수 있다.
