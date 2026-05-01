# MasterHttpRelay Deno Deploy Exit Node

## Files

- `main.ts`
- `deno.json`

## Expected Deno Deploy URL

After deploy, Deno gives you a URL like:

```text
https://YOUR-PROJECT.deno.dev/
```

## Browser GET test

Open the deploy URL in browser. Expected:

```json
{
  "ok": true,
  "service": "MasterHttpRelay Deno Deploy Exit Node",
  "method": "GET",
  "hint": "Use POST with JSON body for relay requests."
}
```

## PowerShell POST test

```powershell
$body = @{
  k = "MRAMIRVAHEDI"
  u = "https://httpbin.org/get"
  m = "GET"
  h = @{}
} | ConvertTo-Json -Depth 10

Invoke-RestMethod `
  -Uri "https://YOUR-PROJECT.deno.dev/" `
  -Method POST `
  -ContentType "application/json" `
  -Body $body `
  -TimeoutSec 60
```

Expected output has:

```text
s
h
b
```

## ChatGPT route test

```powershell
$body = @{
  k = "MRAMIRVAHEDI"
  u = "https://chatgpt.com/"
  m = "GET"
  h = @{
    "user-agent" = "Mozilla/5.0"
    "accept" = "text/html,application/xhtml+xml,application/xml;q=0.9,*/*;q=0.8"
  }
} | ConvertTo-Json -Depth 10

Invoke-RestMethod `
  -Uri "https://YOUR-PROJECT.deno.dev/" `
  -Method POST `
  -ContentType "application/json" `
  -Body $body `
  -TimeoutSec 60
```

If `s` is `200`, it is promising.
If `s` is `403`, Deno Deploy is blocked for ChatGPT.
