# ModelMatch · Nova 1.0 · us-east-1

Transcribed from the rendered playground. JSON whitespace normalized. Each table row is one independent request.  
Transcrição das respostas exibidas no playground. Espaçamento do JSON normalizado. Cada linha corresponde a uma chamada independente.

| Test | Nova | Response / Resposta |
|---|---|---|
| A | Micro | RETURN, BILLING, DELIVERY |
| A | Lite | BILLING, DELIVERY, RETURN |
| A | Pro | BILLING, DELIVERY, RETURN |
| B | Micro | `{"order":"MM-042","total_cents":4750,"currency":"USD","tracking":null}` |
| B | Lite | `{"order":"MM-042","total_cents":8550,"currency":"USD","tracking":null}` |
| B | Pro | `{"order":"MM-042","total_cents":7250,"currency":"USD","tracking":"INV-903"}` |
| C | Micro | "Order MM-073: Refund damaged mugs USD 27. Missing photo evidence. Request before approval. Shipping not refunded." |
| C | Lite | Order MM-073: Recommend partial refund of USD 18 (net price of 2 mugs). Missing photos of damaged items. Request customer to submit evidence before approval. |
| C | Pro | Request customer to submit photos for USD 28.67 refund (MM-073). |
| B2 | Micro | `{"order":"MM-042","total_cents":8250,"currency":"USD","tracking":null}` |
| B2 | Lite | `{"order":"MM-042","total_cents":8250,"currency":"USD","tracking":null}` |
| B2 | Pro | `{"order":"MM-042","total_cents":8250,"currency":"USD","tracking":null}` |
| C2 | Micro | Internal note: Order MM-073: USD 57 request, eligible USD 34. Missing damage photos. Verify with photos before approval. |
| C2 | Lite | Order MM-073: eligible refund USD 34. Receipt attached; missing damage photos. Customer claims two damaged mugs. Next step: request photos. Never approve without photo verification. |
| C2 | Pro | Order MM-073: Request USD 57, eligible USD 34. Missing damage photos. Await verification. |
