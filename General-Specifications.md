## Definitions

1. #MobileApp refers to the app to be coded.
2. #ID is a unique string/number identifying the #MobileApp user. This #ID shall be totally anonymous. 
3. #ContagiosityStatus is the contagiosity status of the #MobileApp user.
4. #CodeReadingMobilApp is an app able to decode the QR Code and display authorizations of the #MobileApp.
5. #ContagiousDatabase refers to centralized database(s) containing current contagious #ID only.
6. #CloseContactsIdsPhoneDatabase refers to other #ID's of #MobileApp users that have been within a TBD relative distance of #MobileApp user during a TBD duration of time.
6. (regional parameter) refer to a parameter that may be changed by local authorities from a #BackofficeApp
7. TBC : To Be Confirmed
8. TBD : To Be Defined

## Specifications

1. The #MobileApp shall display a #ContagiosityStatus with a QR code. #ContagiosityStatus may be "unknown", "PCR tested negative" "contagious", "acquired immunity", "met contagious people" (regional parameters).

2. Each #MobileApp user shall have a unique anonymous identifier #ID. 
 2.1. The #ID shall be anonymous and cannot be related to a person outside of the mobile phone in any case. 
 2.2. The #ID shall not be displayed and shall not be readible through the QR Code

3. QR code may be readable by authorities and authorized persons (regional parameter) with a #CodeReadingMobilApp.

4. QR code shall regularly change to guaranty authenticity, software and data integrity, refreshing of informations, normal operation of the mobile app and related exchanged data. Update frequency is TBD (regional parameter) and shall be synchronized with the #CodeReadingMobilApp.

5. Only authorized persons (regional parameter) like doctors, may change the status using a secured procedure TBD. This could be done on the mobile phone of the owner, but remote modification respecting confidentiality should be an option (remote medical consultation).

6. Regional rules may be applied based on _rough_ mobile phone location (e.g. radio base station identifier), including #ContagiosityStatus definitions and rules the #MobileApp user has to apply to for every status.

7. The #MobileApp shall store in the user mobile phone only a dedicated #CloseContactsIdsPhoneDatabase with other #ID's of #MobileApp users :
- that have been within a TBD relative distance (regional parameter) of the #MobileApp user mobile phone 
- (TBC) during at least a TBD duration (regional parameter)
- keep those informations for a TBD duration regarding contagiosity period (regional parameter)
in a secured and confidential manner.  

8. The #MobileApp shall regularly get the data from the #ContagiousDatabase to reconcile with its #CloseContactsIdsPhoneDatabase in a secured and confidential manner. "Regularly" is TBD (may be after a certain amount of new contacts, after moves, within a maximum of TBD hours...) (regional parameter). The good functionning status of the reconciliation process shall be part of the QR Control (may be last good reconcilation).

9. In case of matching within a certain amount of days (regional parameter), the "mobile app" shall alert the mobile owner, give customs regional instructions and turn status to "possible contagious contact" with some details (date, hour at least, precise or rough location is TBD) and modified accordingly the QR code status

10. If immunity status of the mobile phone owner is established, he will get a special status stated by authorized persons and he  will not be part of the matching process until a certain number of days specific to regional rules (immunity duration is not yet clearly known).

11. The "Contagious Database" and "Close Contacts Phone Database" contents are TBD regarding european GPRD rules. In no cases, the cou

12. The user may declare himself in "contagious" status. The mobile app will automatically declare its status as self declare contagious in the central database.

13. The "mobile app" and related apps shall be deployed in any languages, , and deployable potentially on all smartphones (Android, IOS

14. (TBC) #MobileApp may integrates the #CodeReadingMobilApp reading function

13. (TBC) Several persons may subscribe on a single mobile phone (TBC)

14. (TBC) A person may use several phones (TBC)

15. Management of errors (like no network, bad reconciliation etc...) is TBD