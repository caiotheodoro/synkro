# Brand

One ring cut into five segments, one per backend service. The gaps are the hand-offs between services. One segment has stepped half its width out of the ring: `logistics-engine`, the service that starts the hand-offs.

## Palette

| Role | Light ground `#ffffff` | Dark ground `#0d1117` |
|---|---|---|
| Ink | `#111111` | `#fffff5` |
| Muted | `#666660` | `#9a9a90` |
| Mass (hero segments) | `#d9d8cb` | `#2f3742` |
| Magenta (one shape per drawing) | `#c2188f` (5.50:1) | `#f25fc4` (6.50:1) |

Flat fills only. Magenta marks one thing in each drawing: the `logistics-engine` segment in the mark, and in the hero the gRPC call that service makes.

## Mark

`docs/assets/mark-light.svg`, `mark-dark.svg`, `viewBox="0 0 57.91 57.91"`. It carries no letters.

- A ring 10.5 thick: inner radius 16, outer radius 26.5.
- Five cuts, each a straight slot 5.2 wide, so the segment ends are square and parallel.
- Clockwise from the upper left the segments take 60.1, 82.6, 60.1, 68.2 and 89.0 degrees of the ring, slot centre to slot centre. In order: `api-gateway-auth`, `logistics-engine`, `inventory-sync-service`, `notification-service`, `ai-ml-predictions`.
- The second segment sits 5.25 further out (radii 21.25 to 31.75) and is magenta. The other four are ink.
- In one colour, fill all five with ink. The step out still shows. Segment lengths are drawing, not data.

The earlier logo, `frontend-auth/src/assets/logo.svg`, is a set of concentric blue rings. The app still uses it. This mark keeps the ring and drops the blue.

## Hero

`docs/assets/hero-light.svg`, `hero-dark.svg`, `viewBox="0 0 880 240"`. The same ring opened out and seen from inside: five segments of one arc of radius 3000, 34 thick, 192, 120, 176, 120 and 140 long with 20 between them. The lengths are the mark's. The row starts at `ai-ml-predictions`, so `api-gateway-auth` sits near the middle.

- Segments are mass tone in both files. Each is named by one word of its service name (`predictions`, `gateway`, `logistics`, `inventory`, `notification`) on one baseline under its left end.
- A low half ellipse joins two segments where the README's Services table states a call. All share one height family: 34 above their feet, 56 for the one that spans a segment. Thin ones, 2.5 wide, are token checks at `api-gateway-auth` over HTTP. One magenta one, 5.5 wide, is `logistics-engine` reserving stock in `inventory-sync-service` over gRPC.
- Two call labels name the kinds once each, ending just left of the arc they name: `token check` in muted, `grpc` in ink.
- Every word is lowercase Satoshi Medium at 26, outlined to paths. The font is not in this repository.
- `notification-service` has no call because the table names no caller. RabbitMQ is not drawn: no service here consumes another's exchange.
- The dark file keeps every path and thins the strokes by a tenth.

Mark and hero have no build step. They are static files; edit the paths to change them.
