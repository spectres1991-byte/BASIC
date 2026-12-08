<!-- بسم اللّه الرحمن الرحیم -->

# Calls

Invented data. No network. Each refusal uses this envelope:

```json
{
  "errorCode": "code",
  "message": "what failed and why",
  "next": "what to do next",
  "correlationId": "tracking id, system faults only"
}
```

A business refusal paints the error panel and files nothing. A system fault paints the panel, shows a toast, and carries a tracking id.
