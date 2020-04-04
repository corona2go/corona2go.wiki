## Definitions

1. #MobileApp refers to the app to be coded.
2. #ID is a unique string/number identifying the #MobileApp user. This #ID shall be totally anonymous. 
3. #ContagiosityStatus is the contagiosity status of the #MobileApp user.
4. #CodeReadingMobilApp is an app able to decode the QR Code and display authorization of the #MobileApp.
5. #ContagiousDatabase refers to centralized database(s) containing current contagious #ID only.
6. #CloseContactsIdsPhoneDatabase contains other #ID's of #MobileApp users that have been within a TBD relative distance of #MobileApp user during a TBD duration of time.
6. (regional parameter) refer to a parameter that may be changed by local authorities from a #BackofficeApp
7. TBC : To Be Confirmed
8. TBD : To Be Defined

## Specifications

1. The #MobileApp shall display a #ContagiosityStatus with a QR code. #ContagiosityStatus may be "unknown", "PCR tested negative" "contagious", "acquired immunity", "met contagious people" (regional parameters).

2. Each #MobileApp user shall have a unique anonymous identifier #ID. 
-2.1. The #ID shall be anonymous and cannot be related to a person outside of the mobile phone in any case. 
-2.2. The #ID shall not be displayed and shall not be readible through the QR Code

3. QR code may be readable by authorities and authorized persons (regional parameter) with a #CodeReadingMobilApp.

4. QR code shall regularly change to guaranty authenticity, software and data integrity, refreshing of informations, normal operation of the mobile app and related exchanged data. Update frequency is TBD (regional parameter) and shall be synchronized with the #CodeReadingMobilApp.

5. Only authorized persons (regional parameter) like doctors, may change the status using a secured procedure TBD. This could be done on the mobile phone of the owner, but remote modification respecting confidentiality should be an option (remote medical consultation). Any change of the #ContagiosityStatus on the user "MobileApp" concerning contagiosity shall update as soon as possible the #ContagiousDatabase (creation or deletion).

6. Regional rules may be applied based on _rough_ mobile phone location (e.g. radio base station identifier), including #ContagiosityStatus definitions and rules the #MobileApp user has to apply to for every status.

7. The #MobileApp shall store in the user mobile phone only a dedicated #CloseContactsIdsPhoneDatabase with other #ID's of #MobileApp users :
- that have been within a TBD relative distance (regional parameter) of the #MobileApp user mobile phone 
- (TBC) during at least a TBD duration (regional parameter)
- keep those informations for a TBD duration regarding contagiosity period (regional parameter)
in a secured and confidential manner.  

8. The #MobileApp shall regularly get the data from the #ContagiousDatabase to reconcile with its #CloseContactsIdsPhoneDatabase in a secured and confidential manner. "Regularly" is TBD (may be after a certain amount of new contacts, after moves, within a maximum of TBD hours...) (regional parameter). The good functionning status of the reconciliation process shall be part of the QR Control and is TBD (may be last date/hour reconciliation).

9. In case of contagious matching within TBD days (regional parameter), the #MobileApp shall :
- 9.1. alerts the mobile user
- 9.2. gives customs regional instructions
- 9.3. turns #ContagiosityStatus to "met contagious people" (regional parameters) with some details (date, hour at least, precise or rough location is TBD with local data)
- 9.4. modifies QR code status accordingly

10. If immunity status of the #MobileApp user is established by an authorized medical authority (regional parameters) :
- #ContagiosityStatus will be changed to "immunity acquired" (regional parameter) for a TBD duration (regional parameter as immunity duration is not yet clearly known)
- #MobileApp of the user will suspend the reconciliation process with the #ContagiousDatabase
- (TBC) optionaly (regional parameters) create a new entry in a "ImmunityDatabase" to help health authorities with figures (this database is not strictly necessary for the original purpose of the #MobileApp)
- at the end of the immunity acquired duration it will turn automatically to #ContagiosityStatus "unknown" (regional parameter)

11. The exact content and format of the #ContagiousDatabase are TBD regarding european GPDR rules. They have to be precisely defined to allow exchange/regrouping of regional #ContagiousDatabase (moving user accross countries). 

12. The user may declare himself in "contagious" status. The mobile app will automatically declare its status as self declare contagious in the central database.

13. The "mobile app" and related apps shall be deployed in any languages, , and deployable potentially on all smartphones (Android, IOS

14. (TBC) #MobileApp may integrates the #CodeReadingMobilApp reading function

13. (TBC) Several persons may subscribe on a single mobile phone (TBC)

14. (TBC) A person may use several phones (TBC)

16. An option (regional parameter)  may be to create a separated "Immunity Database" with corresponding #ID's to help health authorities with figures (this database is not strictly necessary for the original purpose of the #MobileApp)

17. (TBC) Regional Parameters (values, tracability, areas) shall be public.

15. Management of errors (like no network, bad reconciliation etc...) is TBD