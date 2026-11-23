Welcome to the 24hrMemecoins wiki!

# 24hrMemecoins

**24hrMemecoins** is a Solana project for launching a pump.fun meme coin tied to a real-world event. The event owner seeds the launch, Switchboard reports live attendance, and the owner’s token holdings are partially or fully burned after a 24-hour window based on attendance.

## How It Works

1. **The owner funds the launch.** By default, $500 is used as the coin’s first purchase on the pump.fun bonding curve.
2. **SOL/USD is fetched from Switchboard.** The dollar amount is converted into a fixed SOL amount at launch time.
3. **Attendance is tracked live.** A Switchboard attendance feed aggregates seat check-ins across every venue.
4. **The window settles after 24 hours.** The final attendance determines how much of the owner’s token bag is burned.

## Arena + NYC Example

The example arena event:

| Venue | Locations | Seats |
|---|---:|---:|
| LA Arena | 1 | 20,000 |
| Additional Seats | 4,000 |
| **Total** | **24,000** |

A sell-out burns the owner’s entire token bag. Half attendance burns half of it. This reduces the remaining supply available to holders.

## Launch Flow

1. The owner creates the coin and makes the initial ~$500 buy in one transaction.
2. The attendance feed updates as visitors check in.
3. After 24 hours, the system reads the final attendance.
4. The owner’s holdings are partially or fully burned using:

   `seats filled ÷ total seats`

### Funding Note

pump.fun does not support directly depositing funds into a pool. Liquidity exists through the bonding curve: the creator’s first buy supplies the seed liquidity.

## SOL/USD Oracle

Set `SB_SOL_USD_FEED` to a Switchboard On-Demand SOL/USD pull feed.

At launch:

- SOL/USD data is fetched from the configured feed.
- The $500 seed is converted into SOL.
- A feed older than `SB_MAX_PRICE_AGE_SEC` causes launch to stop.

## Attendance Oracle

`feeds/attendance-job.json` provides a Switchboard OracleJob template.

The oracle:

- Calls the event’s ticketing or check-in endpoints.
- Aggregates attendance across all venues.
- Reports one `seatsFilled` value.
- Rejects stale values during launch, status checks, and settlement.

The configured endpoint is the trust boundary. A venue or ticketing provider API should be used where possible instead of allowing the artist or organizer to manually enter an attendance number.

## Installation

```bash
npm install