## SWK Settings
```typescript
import { courier, isHttpError } from 'glovo-wrapper';

courier.getSWKSettings(accessToken).then(swk => {
    if (isHttpError(swk)) {
        throw new Error(JSON.stringify(swk.error));
    }

    console.log(swk); // ISWK interface
});
```

**ISWK Interface**
```typescript
interface ISWK {
  code: string;
  currency: string;
  currencyPattern: string;
  timeZone: string;
  languageCode: string;
  maxBillAccount: number;
  cashEnabled: boolean;
  emergencyNumber: string;
}
```

**Example response**
```json
{
    "code": "SWK",
    "currency": "PLN",
    "currencyPattern": "#,##0.00 'zł';-#,##0.00 'zł'",
    "timeZone": "Europe/Warsaw",
    "languageCode": "pl",
    "maxBillAmount": 1200.0,
    "cashEnabled": true,
    "emergencyNumber": "112"
}
```