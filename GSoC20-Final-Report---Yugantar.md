Hi! My name is Yugantar and I was a GSoC20 Student with AnitaB.org during which I've built the all-new Mentorship iOS app using SwiftUI from scratch.

The Mentorship iOS app is the iOS client for the Mentorship System. The Mentorship System is an application that matches women in tech to mentor each other, on career development, through 1:1 relations during a certain period of time.

***

The development of the all-new Mentorship iOS app in SwiftUI has happened in three phases-  
Phase 1:  Parity with the Mentorship Android app  
Phase 2:  Development of the project architecture, new features, and extensive testing  
Phase 3:  New features (backend + iOS), bug fixes, and polishing

### Phase 1 Work
_Parity with the Mentorship Android app_

The Mentorship iOS is an all-new app that has been inspired from the Mentorship android app. Our aim for the first phase was to achieve parity with the android app and have all the features in-place.

#### Important Pull Requests
1. [Login and Sign-Up [UI]](https://github.com/anitab-org/mentorship-ios/pull/35)
2. [Login and Sign-Up [Backend Consumption]](https://github.com/anitab-org/mentorship-ios/pull/36)
3. [Members List [UI + Backend Consumption]](https://github.com/anitab-org/mentorship-ios/pull/39)
4. [Establish proper app flow, fix Travis fail, and remove garbage files](https://github.com/anitab-org/mentorship-ios/pull/42)
5. [Member Detail [UI]](https://github.com/anitab-org/mentorship-ios/pull/51)
6. [Send Request [Backend Consumption]](https://github.com/anitab-org/mentorship-ios/pull/58)
7. [Home Screen [UI]](https://github.com/anitab-org/mentorship-ios/pull/61)
8. [Home Screen [Backend Consumption]](https://github.com/anitab-org/mentorship-ios/pull/66)
9. [User Profile and Editor [UI]](https://github.com/anitab-org/mentorship-ios/pull/70)
10. [Update Profile [Backend Consumption]](https://github.com/anitab-org/mentorship-ios/pull/71)
11. [Settings Screen [UI]](https://github.com/anitab-org/mentorship-ios/pull/73)
12. [Settings About Screen [UI + Web]](https://github.com/anitab-org/mentorship-ios/pull/77)
13. [Complete Settings Implementation and Backend Integration](https://github.com/anitab-org/mentorship-ios/pull/78)
14. [Relation Screen [UI]](https://github.com/anitab-org/mentorship-ios/pull/81)
15. [Relation screen [Backend Consumption]](https://github.com/anitab-org/mentorship-ios/pull/83)
16. [Relation request actions to accept, reject, cancel, and delete request [UI + Backend Consumption]](https://github.com/anitab-org/mentorship-ios/pull/85)

### Phase 2 Work
_Development of the project architecture, new features, and extensive testing_

After achieving parity with the Mentorship android app in the phase 1, our focus in phase 2 was on developing a scalable app architecture (MVVM with Repository pattern), perform comprehensive automated testing, and implement new features including task comments and infinite scrolling.

#### Important Pull Requests
1. [Network Layer Refactoring (with Repository pattern)](https://github.com/anitab-org/mentorship-ios/pull/102)
2. [Comprehensive automated testing (unit + integration)](https://github.com/anitab-org/mentorship-ios/pull/105)
3. [Task Comments [UI + Backend Consumption]](https://github.com/anitab-org/mentorship-ios/pull/106)
4. [Pagination in Members List (Infinite Scrolling) [UI + Backend Consumption]](https://github.com/anitab-org/mentorship-ios/pull/92)

### Phase 3 Work
_New features (backend + iOS), bug fixes, and polishing_

In the last phase, I worked on implementing additional features that would improve the user experience of the app including members search, report violations, and social sign-in. Work on the backend repository has also been done to create new APIs for report violations and social sign-in. Finally, additional polishing and bug fixes have been done.

#### Important Pull Requests
1. [Members Search](https://github.com/anitab-org/mentorship-ios/pull/107)
2. [Report Violations (Backend)](https://github.com/anitab-org/mentorship-backend/pull/712)
3. [Report Violations (App)](https://github.com/anitab-org/mentorship-ios/pull/111)
4. [Social Sign-in (Backend)](https://github.com/anitab-org/mentorship-backend/pull/719/)
5. [Social Sign-in (App)](https://github.com/anitab-org/mentorship-ios/pull/112)
6. [Fixed failing home service test](https://github.com/anitab-org/mentorship-ios/pull/118)