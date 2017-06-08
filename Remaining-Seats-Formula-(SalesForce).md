The SalesForce query for calculating the number of remaining seats.
```
(IF(ISNULL(Registration_Limit__c),null, Registration_Limit__c  - Reserved_Seats__c ))
```