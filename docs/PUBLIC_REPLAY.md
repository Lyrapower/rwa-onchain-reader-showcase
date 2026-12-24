# Replay the historical supply observation

The showcase's first run reports **54,848,168 USYC at Ethereum block 25,843,230**. Its original raw RPC receipts are not public, so the displayed number is a historical report, not an independently reproduced proof. This page is a separate, read-only verification recipe, not the private reader.

## 1. Confirm the asset

[Circle's public contract registry](https://developers.circle.com/tokenized/usyc/smart-contracts) lists the Ethereum token, its NAV oracle, and the BSC token at the addresses shown in the README. These are current registry entries checked December 24, 2026; they do not independently prove the raw historical supply or oracle value at the target block.

Use two independently operated Ethereum **archive-capable** RPC endpoints you are authorized to access. An ordinary public node may prune historical state. On December 24, unauthenticated historical `totalSupply` requests to PublicNode, Alchemy's public endpoint, and dRPC's public endpoint all timed out from our Linux test environment. No live result was obtained. [PublicNode's documentation](https://ethereum.publicnode.com/) explicitly describes token requirements for archive access; [Alchemy's documentation](https://www.alchemy.com/rpc/ethereum) separates public RPC from its private archive-enabled offering.

## 2. Run the public readback

Set `RWA_RPC_A` and `RWA_RPC_B` locally to your own two RPC URLs. Keep credentials private. Python 3.11+ standard library only. No wallet, signer, transfer, or private product code; only public chain reads.

Paste this block into a terminal after setting the variables:

```sh
python3 - <<'PYTHON'
import json, os, re, sys, urllib.request
from urllib.parse import urlsplit
from datetime import datetime, timezone

BLOCK = "0x18a561e"  # 25,843,230
TOKEN = "0x136471a34f6ef19fE571EFFC1CA711fdb8E49f2b"
SOURCE = "https://developers.circle.com/tokenized/usyc/smart-contracts"

class VerificationError(Exception):
    pass

def require(ok, reason):
    if not ok:
        raise VerificationError(reason)

def rpc(url, method, params):
    payload = {"jsonrpc": "2.0", "id": 1, "method": method, "params": params}
    req = urllib.request.Request(url, data=json.dumps(payload).encode(),
                                 headers={"Content-Type": "application/json"})
    with urllib.request.urlopen(req, timeout=10) as response:
        raw = response.read(1_000_001)
    require(len(raw) <= 1_000_000, "response too large")
    msg = json.loads(raw)
    require(type(msg) is dict and msg.get("jsonrpc") == "2.0" and
            type(msg.get("id")) is int and msg["id"] == 1 and
            "result" in msg and "error" not in msg, "invalid RPC result")
    return msg["result"]

def uint(raw):
    require(type(raw) is str and re.fullmatch(r"0x[0-9a-fA-F]{64}", raw),
            "invalid uint256 ABI")
    return int(raw, 16)

def token_call(url, selector):
    return rpc(url, "eth_call", [{"to": TOKEN, "data": selector}, BLOCK])

def block_hash(url):
    obj = rpc(url, "eth_getBlockByNumber", [BLOCK, False])
    require(type(obj) is dict and obj.get("number") == BLOCK and
            type(obj.get("hash")) is str and
            re.fullmatch(r"0x[0-9a-fA-F]{64}", obj["hash"]), "missing block")
    return obj["hash"].lower()

def read(url):
    require(rpc(url, "eth_chainId", []) == "0x1", "wrong network")
    before = block_hash(url)
    # Standard ABI dynamic-string encoding of USYC (offset=32, length=4).
    symbol = token_call(url, "0x95d89b41")
    expect = "0x" + f"{32:064x}{4:064x}" + "55535943" + "0" * 56
    require(type(symbol) is str and symbol.lower() == expect, "wrong symbol")
    decimals = uint(token_call(url, "0x313ce567"))
    require(decimals <= 255, "invalid decimals")
    supply = uint(token_call(url, "0x18160ddd"))
    require(block_hash(url) == before, "block changed")
    return before, decimals, supply

def decimal_string(n, d):
    digits = str(n).zfill(d + 1)
    return digits if d == 0 else digits[:-d] + "." + digits[-d:]

try:
    a, b = os.environ["RWA_RPC_A"], os.environ["RWA_RPC_B"]
    hosts = [urlsplit(x).hostname for x in (a, b)]
    require(all(hosts) and hosts[0] != hosts[1], "use distinct provider hosts")
    left, right = read(a), read(b)
    require(left == right, "block/decimals/supply dispute")
    block, decimals, raw = left
    print(json.dumps({"status": "two_endpoints_agree", "chain_id": 1,
                      "symbol": "USYC", "contract": TOKEN,
                      "block": int(BLOCK, 16), "block_hash": block,
                      "decimals": decimals, "totalSupply_raw": str(raw),
                      "totalSupply": decimal_string(raw, decimals),
                      "registry_source": SOURCE,
                      "observed_utc": datetime.now(timezone.utc).isoformat()},
                     indent=2))
except Exception as exc:
    # Do not print RPC URLs or server error bodies: they can contain keys.
    reason = str(exc) if type(exc) is VerificationError else type(exc).__name__
    print("NOT VERIFIED: " + reason, file=sys.stderr)
    sys.exit(1)
PYTHON
```

The command must return a nonzero exit and no supply figure when the chain, symbol, response identity, block hash, decimals, or raw supply cannot be established. One endpoint cannot stand in for two. Compare the exact decimal-string result to the displayed historical amount; if different, retain both observations and investigate rather than replacing evidence.

The `two_endpoints_agree` label means these two endpoints reported matching values and block hashes, not that their upstream operators are necessarily independent or that the fund's off-chain holdings are attested. The old `witnesses_agree` label is not promoted. No NAV/price or cross-chain supply is reproduced here.

## 3. What was actually tested

The exact Python snippet passed 11 local test scenarios with two simulated JSON-RPC responders and a synthetic supply value: one complete match and ten rejected negatives (conflicting block hashes, wrong chain, wrong symbol, mismatched decimals or raw supply, malformed response ID, RPC error, missing historical block, changed block during the read, identical provider hostnames). These are transport/validation fixtures, not Ethereum historical evidence.

The public endpoint historical call attempts timed out. Original witness receipts remain unavailable; historical figure is **NOT INDEPENDENTLY REPRODUCED**. [Ethereum JSON-RPC reference](https://ethereum.org/developers/docs/apis/json-rpc/) describes the block parameter and read-only `eth_call`. See [card format](CARD_FORMAT.md) for the missing original evidence fields.
