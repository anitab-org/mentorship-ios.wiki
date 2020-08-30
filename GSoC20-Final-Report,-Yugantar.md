Hi! My name is Yugantar and I was a GSoC20 Student with AnitaB.org during which I've built the all-new Mentorship iOS app using SwiftUI from scratch.

The Mentorship iOS app is the iOS client for the Mentorship System, which is an application that matches women in technology to mentor each other, on career development, through 1:1 relations during a certain period of time.

#### [Final Demo](https://youtu.be/6kpjsukMWX0)

#### Mentorship iOS Team
* [Anna](https://github.com/annabauza) - Project Manager
* [Ginny](https://github.com/sunjunkie) - Mentor
* [Vatsal](https://github.com/vatsalkul) - Mentor
* [Akanksha](https://github.com/ApheleiaS) - Mentor
* [Yugantar](https://github.com/yugantarjain) - Student

#### Repositories Worked On
* [Mentorship iOS](https://github.com/anitab-org/mentorship-ios) (Main)
* [Mentorship Backend](https://github.com/anitab-org/mentorship-backend)

#### Scrum Check-ins
* [Daily Scrum check-ins](https://anitab-org.zulipchat.com/#narrow/stream/237640-checkins/topic/Yugantar.20-.20GSoC20.20Student)

## Work and Pull Requests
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
1. [Members Search [UI + Backend Consumption]](https://github.com/anitab-org/mentorship-ios/pull/107)
2. [Report Violations (Backend)](https://github.com/anitab-org/mentorship-backend/pull/712)
3. [Report Violations (App) [UI + Backend Consumption]](https://github.com/anitab-org/mentorship-ios/pull/111)
4. [Social Sign-in (Backend)](https://github.com/anitab-org/mentorship-backend/pull/719/)
5. [Social Sign-in (App) [UI + Apple/Google API + Backend Consumption]](https://github.com/anitab-org/mentorship-ios/pull/112)
6. [Fixed failing home service test](https://github.com/anitab-org/mentorship-ios/pull/118)
7. [Robust Service Tests + Travis CI Configuration](https://github.com/anitab-org/mentorship-ios/pull/120)

## Blog Posts
Throughout the GSoC coding period, I've published weekly blog posts on the progress of the project and the technologies used in it. 
In total, I've published 13 blog posts as part of my GSoC work, 1 in community bonding period and 12 in coding period. The blog posts are listed as follows-

1. [My journey of getting into GSoC’20](https://medium.com/anitab-org-open-source/my-journey-of-getting-into-gsoc20-53be2c65d79a?source=friends_link&sk=e106985e07487031272025fed91e33be)
2. [My first week of GSoC coding period](https://medium.com/anitab-org-open-source/my-first-week-of-gsoc-coding-period-21d4b219ef83?source=friends_link&sk=1b6df0f9c4101c94ebf1f30a391da102)
3. [Working with AnitaB.org as a GSoC student](https://medium.com/anitab-org-open-source/my-second-week-of-coding-in-gsoc20-8e7af10f0db2?source=friends_link&sk=6f603a35676fe05ec536a4c64a8ba603)
4. [My third week of coding in GSoC’20 and the power of the Combine framework](https://medium.com/dev-genius/my-third-week-of-coding-in-gsoc20-ee789109307f?source=friends_link&sk=ff0319cdcfbd4f707c75ef8481b02a1d)
5. [Dub Dub week in GSoC](https://medium.com/dev-genius/dub-dub-week-in-gsoc-9415c67a684d?source=friends_link&sk=b6c9432387c23603ecd55aa122dcf8b3)
6. [A Tour of Generic Programming in the Mentorship iOS App](https://medium.com/swlh/a-tour-of-generic-programming-in-the-mentorship-ios-app-7f79b918ca36?source=friends_link&sk=0dd62040a00f284208022a26b08b1254)
7. [Two tips I got from Apple engineers to avoid Memory Leaks and increase efficiency in SwiftUI](https://medium.com/dev-genius/two-tips-i-got-from-apple-engineers-to-avoid-memory-leaks-and-increase-efficiency-in-swiftui-72be71c652f3?source=friends_link&sk=d63e4279235a885949257e47d7765b65)
8. [Easy Pagination in SwiftUI](https://medium.com/swlh/easy-pagination-in-swiftui-da9e1fe3e25e?source=friends_link&sk=6537e53e4c9f6b0f461b63f6084b201f)
9. [Unit Test Networking Code in Swift Without Making Loads of Mock Classes](https://medium.com/dev-genius/unit-test-networking-code-in-swift-without-making-loads-of-mock-classes-74489d0b12a8?source=friends_link&sk=36fd70fe63fa9bd108f60d3efd28d546)
10. [Implement native Search Bar in SwiftUI](https://medium.com/@yugantarjain/implement-native-search-bar-in-swiftui-664a6b944538?source=friends_link&sk=02c786d35cb6e9e7654eec762241ceb6)
11. [Implement Sign-In with Google in a SwiftUI App](https://medium.com/dev-genius/implement-sign-in-with-google-in-a-swiftui-app-4870fae8d42c?source=friends_link&sk=6992642b4636ba6d8c6509335512ecff)
12. [Implement Sign in with Apple in a SwiftUI App](https://medium.com/swlh/implement-sign-in-with-apple-in-a-swiftui-app-85a77df892f8?source=friends_link&sk=4140ef1f4a842d44271cbbdb586e853e)
13. [Configuring Travis CI for Xcode projects](https://medium.com/dev-genius/configuring-travis-ci-for-xcode-projects-6a87d4375827?source=friends_link&sk=e2105f542d4a1ad4b2acc4790fdc35fe)

## Challenges
* Effective communication in a remote environment
* Balance between scalability and the current needs of the project
* Lots of new technologies (SwiftUI, Combine, XCTest, Flask, MVVM); lots of research and learning
* Complete clarity about the exact specifications of some features

## Takeaways
* SwiftUI + Combine
* MVVM and Separation of Concerns
* Automated Testing (Unit + Integration)
* Project Documentation
* Backend and Flask (Python)
* Effective communication
* True meaning of Mentorship
* Flexibility

## Overall Experience
My overall experience in one phrase would be - huge learning experience!
Not only have I learned a lot of new technologies during this GSoC (SwiftUI, Combine, MVVM, Repository pattern, Backend, Flask, Python, Keychain, Localization, etc), but I've also learned a lot about how organizations function (especially an open-source organization), how the admins and mentors function, how the community moves forward, how we can maintain security in an open-source project, and a lot more!