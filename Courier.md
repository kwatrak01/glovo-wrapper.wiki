## SWK Settings
```typescript
getSWKSettings(accessToken: string)
```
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

## Me
```typescript
getMe(accessToken: string)
```
```typescript
import { courier, isHttpError } from 'glovo-wrapper';

courier.getMe(accessToken).then(me => {
    if (isHttpError(me)) {
        throw new Error(JSON.stringify(me.error));
    }

    console.log(me); // IMe interface
});
```

**IMe Interface**
```typescript
interface IMe {
  allowCompensationUpgrade: boolean;
  autoAssignmentEnabled: boolean;
  cityCode: string;
  compensationUpgradeAvailable: boolean;
  countryCode: string;
  email: string;
  excellenceScore: number;
  excellenceScoreInfo: IExelenceScoreInfo;
  fidelityScore: number;
  forceNewPassword: boolean;
  formattedExcellenceScore: string;
  id: number;
  mapTransport: string;
  name: string;
  phoneNumber: IPhoneNumber;
  pictureUrl: string;
  preferredLanguage: string;
  rating: number;
  transport: string;
  type: string;
}
```

**Example response**
```json
{
    "id": 123456789,
    "urn": "glv:courier:urn",
    "type": "Courier",
    "name": "James",
    "email": "james@gmail.com",
    "picture": "ProfilePhotos/James_123456789",
    "pictureUrl": "https://res.cloudinary.com/glovoapp/image/upload/w_360,h_360,c_fill,g_face/w_240/ProfilePhotos/James_123456789.jpeg",
    "preferredLanguage": "pl",
    "transport": "CAR",
    "cityCode": "SWK",
    "forceNewPassword": false,
    "autoAssignmentEnabled": true,
    "mcc": false,
    "fidelityScore": 100,
    "rating": 4.5,
    "excellenceScore": 100,
    "formattedExcellenceScore": "--",
    "phoneNumber": {
        "number": "+48123456789",
        "countryCode": "PL"
    },
    "compensationUpgradeAvailable": false,
    "isCompensationUpgradeAvailable": false,
    "compensationUpgradeExplanation": null,
    "allowCompensationUpgrade": true,
    "countryCode": "PL",
    "mapTransport": "CAR",
    "selectedTransport": {
        "type": "CAR",
        "text": "Nieelektryczny"
    },
    "identityVerification": null,
    "excellenceScoreInfo": {
        "title": "Wynik doskonałości",
        "score": "4,0",
        "message": null,
        "version": 4
    }
}
```

## Profile
```typescript
getProfile(accessToken: string)
```
```typescript
import { courier, isHttpError } from 'glovo-wrapper';

courier.getProfile(accessToken).then(profile => {
    if (isHttpError(profile)) {
        throw new Error(JSON.stringify(profile.error));
    }

    console.log(profile); // IProfile interface
});
```

**IProfile Interface**
```typescript
interface IProfile {
  header: IProfileHeader;
  options: object[];
}

interface IProfileHeader {
  excellenceScore: string | null;
  excellenceScoreDescription: string | null;
  hideExcellenceScore: boolean;
  imageUrl: string;
  isCertified: boolean;
  message: string;
  performanceTitle: string;
  showCourierRating: boolean;
  showExcellenceScoreV4: boolean;
}
```

**Example response**
```json
{
    "header": {
        "message": "Witaj, James!",
        "imageUrl": "https://res.cloudinary.com/glovoapp/image/upload/c_thumb,g_face,q_auto,f_webp,w_360,h_360,z_0.5/ProfilePhotos/James)123456789.jpeg",
        "excellenceScore": "4,0",
        "isCertified": false,
        "excellenceScoreDescription": null,
        "showExcellenceScoreV4": true,
        "showCourierRating": false,
        "hideExcellenceScore": false,
        "onlineStatus": null,
        "notificationMessages": null,
        "performanceTitle": "Wynik doskonałości",
        "fleetManagementStatus": null
    },
    "options": [
        {
            "title": "Jestem do dyspozycji",
            "description": null,
            "type": "auto_assign_orders",
            "payload": {
                "disabledTitle": "Nie mogę teraz pracować",
                "interactive": true,
                "disabledDescription": "Po zameldowaniu możesz rozpocząć przyjmowanie zamówień w zarezerwowanych godzinach.",
                "enabledTitle": "Jestem do dyspozycji",
                "enabled": true,
                "enabledDescription": "Po zameldowaniu możesz rozpocząć przyjmowanie zamówień w zarezerwowanych godzinach."
            },
            "iconId": "settings"
        },
        {
            "title": "Aplikacja do nawigacji",
            "description": null,
            "type": "navigation_app",
            "payload": null,
            "iconId": "navigation"
        },
        {
            "title": "Informacje osobiste",
            "description": null,
            "type": "personal_info",
            "payload": null,
            "iconId": "profile"
        },
        {
            "title": "Aktualizacja aplikacji",
            "description": "Twoja aplikacja jest aktualna",
            "type": "release_status",
            "payload": {
                "state": "GREEN"
            },
            "iconId": "download"
        },
        {
            "title": "Zapraszaj i zarabiaj",
            "description": null,
            "type": "courier_referral",
            "payload": null,
            "iconId": "customers"
        },
        {
            "title": "Portal dla kurierów",
            "description": null,
            "type": "courier_web",
            "payload": {
                "url": "https://delivery.glovoapp.com/PL"
            },
            "iconId": "question"
        },
        {
            "title": "Skontaktuj się z obsługą",
            "description": null,
            "type": "contact_support",
            "payload": null,
            "iconId": "chat"
        },
        {
            "title": "Ubezpieczenie",
            "description": null,
            "type": "courier_web",
            "payload": {
                "url": "https://glovo.qover.com/"
            },
            "iconId": "receipt"
        }
    ]
}
```

## Challanges
```typescript
getChallanges(accessToken: string)
```
```typescript
import { courier, isHttpError } from 'glovo-wrapper';

courier.getChallanges(accessToken).then(challanges => {
    if (isHttpError(challanges)) {
        throw new Error(JSON.stringify(challanges.error));
    }

    console.log(challanges); // IChallenges interface
});
```

**IChallenges Interface**
```typescript
interface IChallenges {
  challengesSections: IChallengeSection[];
  challengesUpdated: boolean;
}

interface IChallengeSection {
  title: string;
  challenges: IChallenge[];
}

interface IChallenge {
  chipText: string | null;
  description: string;
  expiration: string;
  iconId: string;
  id: number;
  period: string;
  style: string;
  title: string;
  warningIconId: string | null;
}
```

**Example response**
```json
{
    "challengesUpdated": false,
    "onboarding": null,
    "challengesSections": [
        {
            "title": "Poprzednie",
            "challenges": [
                {
                    "id": 34567,
                    "iconId": "flag",
                    "title": "Etap",
                    "description": "Wyzwanie nieukończone.",
                    "expiration": "Ukończono",
                    "period": "26 paź",
                    "chipText": null,
                    "warningIconId": null,
                    "progressInfo": {
                        "currentValue": 0,
                        "goalValue": 40,
                        "challengeActive": false
                    },
                    "style": "summer"
                }
            ]
        }
    ]
}
```

## Deliveries
```typescript
getDeliveries(accessToken: string)
```
```typescript
import { courier, isHttpError } from 'glovo-wrapper';

courier.getDeliveries(accessToken).then(deliveries => {
    if (isHttpError(deliveries)) {
        throw new Error(JSON.stringify(deliveries.error));
    }

    console.log(deliveries); // IDelivery interface
});
```

**IDelivery Interface**
```typescript
interface IDelivery {
  activeDeliveries: IActiveDelivery;
  currentDaySummary: IDeliverySummary;
}

interface IActiveDelivery {
  cashBalance: string;
  dedicatedSlot: string | null;
  emptyDeliveryReason: IEmptyDeliveryReason;
  hideSelfReassignedDeliveries: boolean;
  inCoolOff: boolean;
  isLastReassignment: boolean;
  nextSlot: string | null;
  nextSlotSelfKickOutNotStarted: string | null;
  remainingCoolOffDuration: number;
  totalCoolOffDuration: number;
}

interface IDeliverySummary {
  earnings: string;
  id: number | null;
}
```

**Example response**
```json
{
    "activeDeliveries": {
        "dedicatedSlot": null,
        "cashBalance": "35,00 zł",
        "newSelfReassignmentEnabled": true,
        "hideSelfReassignedDeliveries": true,
        "newSelfReassignmentTimerEnabled": false,
        "nextSlot": null,
        "nextSlotSelfKickOutNotStarted": null,
        "deliveries": [],
        "isLastReassignment": true,
        "prepositioning": [],
        "inCoolOff": false,
        "remainingCoolOffDuration": 0,
        "totalCoolOffDuration": -1,
        "emptyDeliveryReason": {
            "title": "Nie ma zaplanowanych bloków czasowych",
            "description": "Zapisz kolejne bloki czasowe w kalendarzu.",
            "label": null,
            "bookingStatus": "NO_BOOKED_SLOTS"
        }
    },
    "currentDaySummary": {
        "id": null,
        "earnings": "0"
    }
}
```

## Check In
**Warning!** _`checkIn()` method returns object only when you have booked slot. Otherwise returns `undefined`_
```typescript
checkIn(accessToken: string)
```
```typescript
import { courier, isHttpError } from 'glovo-wrapper';

courier.checkIn(accessToken).then(checkin => {
    if (checkin === undefined) {
        console.log("No check in info");
        return;
    }
    if (isHttpError(checkin)) {
        throw new Error(JSON.stringify(checkin.error));
    }

    console.log(checkin); // ICheckIn interface
});
```

**ICheckIn Interface**
```typescript
interface ICheckIn {
  body: string | null;
  checkinState: string | null;
  checkinType: string | null;
  extraInfo: string | null;
  note: string | null;
  timeInfo: string | null;
  title: string | null;
}
```

**Example response**
```json
{
    "title": "Twój następny blok zaczyna się w",
    "body": "N, 16 kwi, 19:00",
    "note": null,
    "timeInfo": null,
    "ctaTitle": null,
    "checkinType": "REGULAR",
    "checkinState": "NOT_ALLOWED",
    "extraInfo": null
}
```

## Reports
```typescript
getReports(accessToken: string, limit: number = 20, offset: number = 0)
```
```typescript
import { courier, isHttpError } from 'glovo-wrapper';

courier.getReports(accessToken, 20, 0).then(reports => {
    if (isHttpError(reports)) {
        throw new Error(JSON.stringify(reports.error));
    }

    console.log(reports); // IReports interface
});
```

**IReports Interface**
```typescript
interface IReports {
  periodsSummary: IReport[];
}

interface IReport {
  id: number;
  title: string;
  current: boolean;
  totalEarnings: string;
}
```

**Example response**
```json
{
    "periodsSummary": [
        {
            "id": 21345678,
            "title": "Od 10 kwi do teraz",
            "current": true,
            "totalEarnings": "0,00 zł"
        },
        {
            "id": 05564377,
            "title": "27 mar – 09 kwi",
            "current": false,
            "totalEarnings": "999,56 zł"
        },
        {
            "id": 11111111,
            "title": "13 mar – 26 mar",
            "current": false,
            "totalEarnings": "0,00 zł"
        }
    ]
}
```

## Calendar
```typescript
getCalendar(accessToken: string)
```
```typescript
import { courier, isHttpError } from 'glovo-wrapper';

courier.getCalendar(accessToken).then(calendar => {
    if (isHttpError(calendar)) {
        throw new Error(JSON.stringify(calendar.error));
    }

    console.log(calendar); // ICalendar interface
});
```

**ICalendar Interface**
```typescript
interface ICalendar {
  calendarBlockInfo: string | null;
  countdown: number;
  currentLocaleTime: number;
  days: ICalendarDay[];
  nextShiftLabel: string | null;
}

interface ICalendarDay {
  date: number;
  name: string;
  slots: ICalendarSlot[];
  zoneVersion: number;
}

interface ICalendarSlot {
  duration: number;
  endTime: number;
  id: number;
  isInProgress: boolean;
  isUnbookable: boolean;
  startTime: number;
  status: string;
  tags: ICalendarSlotTag[];
}

interface ICalendarSlotTag {
  activated: boolean;
  label: string;
  shortLabel: string;
  type: string;
}
```

**Example response**
```json
{
    "calendarBlockInfo": null,
    "currentLocaleTime": 1681564719266,
    "nextShiftLabel": null,
    "days": [
        {
            "name": "SO",
            "zoneVersion": 1,
            "slots": [
                {
                    "status": "UNAVAILABLE",
                    "isUnbookable": false,
                    "id": 27538659,
                    "endTime": 1681520400000,
                    "isInProgress": false,
                    "addresses": null,
                    "duration": 3600000,
                    "startTime": 1681516800000,
                    "tags": [
                        {
                            "type": "BONUS",
                            "label": "x 1.5",
                            "shortLabel": "x 1.5",
                            "activated": true
                        },
                        {
                            "type": "GUARANTEED_PAYMENT",
                            "label": "MINIMUM 26,00 zł/h",
                            "shortLabel": "26,00 zł/h",
                            "activated": true
                        }
                    ],
                    "hasAddress": false,
                    "zoneInfo": {
                        "zoneCode": "zone_0",
                        "version": 1,
                        "minGapForConsecutiveBooking": 30,
                        "acronym": null
                    }
                },
            ],
            "date": 1681516800000,
            "tags": []
        },
    ],
    "countdown": 0
}
```

## Report Details
```typescript
getReportDetails(accessToken: string, reportId: number)
```
```typescript
import { courier, isHttpError } from 'glovo-wrapper';

courier.getReportDetails(accessToken, 12345678).then(details => {
    if (isHttpError(details)) {
        throw new Error(JSON.stringify(details.error));
    }

    console.log(details); // IReportDetail interface
});
```

**IReportDetail Interface**
```typescript
interface IReportDetail {
  containsArchivedDeliveries: boolean;
  days: IReportDetailDay[];
}

interface IReportDetailDay {
  deliveries: IReportDetailDayDelivery[];
  details: IReportDetailDayDetail[];
}

interface IReportDetailDayDelivery {
  deliveryId: number;
  firstOrderCancelled: boolean;
  firstOrderCode: string;
  id: number;
  isArchived: boolean;
  multiplier: string | null;
  orders: IReportDetailDayDeliveryOrder[];
  secondOrderCancelled: boolean;
  secondOrderCode: string | null;
  startTime: string;
  tips: string;
  totalEarnings: string;
}

interface IReportDetailDayDeliveryOrder {
  code: string;
  status: string;
}

interface IReportDetailDayDetail {
  amount: string;
  description: string | null;
  name: string;
  type: string;
}
```

**Example response**
```json
{
    "id": 3089765,
    "title": "27 mar – 09 kwi",
    "earnings": "999,56 zł",
    "details": [
        {
            "name": "Zarobki za dostawy",
            "amount": "123,09 zł",
            "type": "DELIVERY_EARNINGS",
            "description": null
        },
        {
            "name": "Napiwki",
            "amount": "77,00 zł",
            "type": "TIPS",
            "description": null
        },
        {
            "name": "Promo",
            "amount": "10,10 zł",
            "type": "BONUSES",
            "description": null
        },
        {
            "name": "Korekty",
            "amount": "-4,92 zł",
            "type": "ADJUSTMENTS",
            "description": null
        },
        {
            "name": "Gwarantowane zarobki",
            "amount": "600,43 zł",
            "type": "GUARANTEED_EARNINGS",
            "description": null
        },
        {
            "name": "Wypłata gotówki",
            "amount": "0,00 zł",
            "type": "CASHOUT",
            "description": "Zarobki wypłacone w gotówce"
        },
        {
            "name": "Zarobki oczekujące",
            "amount": "999,56 zł",
            "type": "PENDING_EARNINGS",
            "description": "Zarobki do wypłacenia"
        }
    ],
    "days": [
        {
            "id": 12345678,
            "title": "08 kwietnia",
            "earnings": "25,00 zł",
            "details": [
                {
                    "name": "Zarobki za dostawy",
                    "amount": "0,00 zł",
                    "type": "DELIVERY_EARNINGS",
                    "description": null
                },
                {
                    "name": "Napiwki",
                    "amount": "0,00 zł",
                    "type": "TIPS",
                    "description": null
                },
                {
                    "name": "Promo",
                    "amount": "0,00 zł",
                    "type": "BONUSES",
                    "description": null
                },
                {
                    "name": "Gwarantowane zarobki",
                    "amount": "25,00 zł",
                    "type": "GUARANTEED_EARNINGS",
                    "description": null
                },
                {
                    "name": "Wypłata gotówki",
                    "amount": "0,00 zł",
                    "type": "CASHOUT",
                    "description": "Zarobki wypłacone w gotówce"
                },
                {
                    "name": "Zarobki oczekujące",
                    "amount": "25,00 zł",
                    "type": "PENDING_EARNINGS",
                    "description": "Zarobki do wypłacenia"
                }
            ],
            "deliveries": []
        },
        {
            "id": 44563347,
            "title": "07 kwietnia",
            "earnings": "666,13 zł",
            "details": [
                {
                    "name": "Zarobki za dostawy",
                    "amount": "45,03 zł",
                    "type": "DELIVERY_EARNINGS",
                    "description": null
                },
                {
                    "name": "Napiwki",
                    "amount": "0,00 zł",
                    "type": "TIPS",
                    "description": null
                },
                {
                    "name": "Promo",
                    "amount": "100,01 zł",
                    "type": "BONUSES",
                    "description": null
                },
                {
                    "name": "Gwarantowane zarobki",
                    "amount": "77,09 zł",
                    "type": "GUARANTEED_EARNINGS",
                    "description": null
                },
                {
                    "name": "Wypłata gotówki",
                    "amount": "0,00 zł",
                    "type": "CASHOUT",
                    "description": "Zarobki wypłacone w gotówce"
                },
                {
                    "name": "Zarobki oczekujące",
                    "amount": "150,13 zł",
                    "type": "PENDING_EARNINGS",
                    "description": "Zarobki do wypłacenia"
                }
            ],
            "deliveries": [
                {
                    "id": 99675467,
                    "firstOrderCode": "SWLRUHMC1",
                    "secondOrderCode": null,
                    "totalEarnings": "11,08 zł",
                    "startTime": "14:46",
                    "tips": "0,00 zł",
                    "firstOrderCancelled": false,
                    "secondOrderCancelled": null,
                    "orders": [
                        {
                            "code": "WHJLHMC1",
                            "status": "DELIVERED"
                        }
                    ],
                    "multiplier": null,
                    "deliveryId": 99067564,
                    "isArchived": false
                }
            ]
        }
    ],
    "containsArchivedDeliveries": false
}
```

## Booking slots
**Warning!** If slot wasn't successfully booked, `isHttpError()` method returns `true`. For more than one slot, use `bookSlots()` method.
```typescript
bookSlot(accessToken: string, slotId: number, slotBooked: boolean) // slotBooked = true, book free slot | slotBooked = false, unbook booked slot
bookSlots(accessToken: string, slotIds: number[], slotBooked: boolean) // slotBooked = true, book free slot | slotBooked = false, unbook booked slot
```
```typescript
import { courier, isHttpError } from 'glovo-wrapper';

// Book single slot
courier.bookSlot(accessToken, 12345678, true).then(book => {
    if (isHttpError(book)) {
        throw new Error(JSON.stringify(book.error));
    }

    console.log(book); // ICalendar interface
});

// Book multiple slots (example)
courier.getCalendar(accessToken).then(calendar => {
    if (isHttpError(calendar)) {
        throw new Error(JSON.stringify(calendar.error));
    }

    calendar?.days.forEach(day => {
        const freeSlots = day.slots.filter(slot => slot.status === courier.CalendarSlotStatus.AVAILABLE && slot.isUnbookable);
        if (freeSlots.length > 0) {
            console.log(`Free booked hours on ${day.name}`)
            const ids: number[] = [];
            freeSlots.forEach(slot => {
                ids.push(slot.id);
            });

            courier.bookSlots(accessToken, ids, true).then(books => {
                books.forEach(promiseBook => {
                    promiseBook.then(book => {
                        if (isHttpError(book)) {
                            console.log(book.error);
                            return;
                        }
                        console.log(`-> Booked slot!`);
                    }).catch(console.error);
                });
            }).catch(console.error);
        }
    })
})
```

**ICalendar Interface** _Above_

**Example response**
_ICalendar response_