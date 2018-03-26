API is **VOLUNTEERS_BASED_URL**//api/v1/public/volunteers/getEarlyEntrance?userEmail=_USER_PROFILE_EMAIL_

***

## Validations:
1. Headers' **token** is non-empty and is equal to agreed secret
2. _USER_PROFILE_EMAIL_ is non-empty

***

## Response schema fields
1. ### earlyEntranceDate
*  _null_ - early entrance is not allowed
*  _date string in format **yyyy-mm-dd**_ - first date allowed for early entrance for volunteer