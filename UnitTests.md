# Unit tests

- [Unit tests](#unit-tests)
  - [Choose a unit to test](#choose-a-unit-to-test)
  - [Choose a behavior to test](#choose-a-behavior-to-test)
  - [Define the necessary preparations](#define-the-necessary-preparations)
    - [Mocking](#mocking)
  - [Define the actions](#define-the-actions)
  - [Define expected behavior](#define-expected-behavior)
  - [Summary](#summary)
  - [Other tests](#other-tests)


Unit tests serve to test the smallest testable parts called units. In our case, because we are using Redux architecture, unit testing was performed for reducers and middleware.

To write a test we can follow the following steps:

1. Choose a unit to test (e.g. reducer, middleware)


2. Choose a behavior to test (e.g. a function with certain set o parameters)

3. Define the necessary preparations (e.g. special settings, objects, inputs)

4. Define the actions (i.e. actions that support the behavior)

5. Define expected behavior (i.e. what should the outcome of certain action be)

Let's view those steps in detail.

## Choose a unit to test
Unit testing is performed for units, the smallest parts of the application that we can test. 

After choosing a unit to test, we should create a file, which will contain our tests.

For the sake of the demonstration we will use the [***AuthorizationMiddleware***](https://github.com/Starlight13/Logotime-Flutter/blob/master/lib/middleware/authorization_middleware.dart).

Now we'll create a file ***test/middleware/authorization_middleware_test.dart***.

![Getting Started](images/file_creation.png)

Create main function, in which we will soon write our tests and import the flutter_test package.

```dart
import 'package:flutter_test/flutter_test.dart';

void main() {
  //tests will go in here
}
```

## Choose a behavior to test

For testing a unit we need to choose the business logic to test.

Let's test the case, when the *refresh token is expired*. For this create a unit test with a proper description.

```dart
void main() {
  test('Authorization middleware - refresh token expired', () async {});
}
```

## Define the necessary preparations

If we look at AuthorizationMiddleware [code](https://github.com/Starlight13/Logotime-Flutter/blob/master/lib/middleware/authorization_middleware.dart) and BaseMiddleware [code](https://github.com/Starlight13/Logotime-Flutter/blob/master/lib/middleware/base_middleware.dart), we'll see the components required for it's functionality:

1. To call the middleware we use 

    ```dart
    call(Store<AppState> store, action, NextDispatcher next)
    ```
    So well need a store, action and next dispatcher.


2. To initialize the middleware we'll need a userNetworkService.

    ```dart
    final IUserNetworkService userNetworkService;

    AuthorizationMiddleware({required this.userNetworkService});
    ```

Some of the objects have certain properties, which can damage our test and make the outcome unpredictable:

1. The object is complex


2. It is difficult to control the output of the "helper" objects

As the unit is tested in isolation, it's behavior should not be affected by unexpected outcomes of other units.

So to prepare for testing we'll need to mock other complex objects.

---
### Mocking
>Mocking is creating objects that simulate the behavior of real objects. It is often used for unit testing.\
>Mocking in Flutter can be performed with the help of mockito package.\
>To generate mocks we will add an annotation to our main function.
```dart
@GenerateNiceMocks([
  MockSpec<IUserNetworkService>(),
  MockSpec<Store<AppState>>(),
])
void main() {
  //tests will go in here
}
```

>After running the build_runner, we'll get a *authorization_middleware_test.dart.mocks* file and can use the mocks in our tests.\
>Mocks can also be created by extending the Mock class:
```dart
import 'package:mockito/mockito.dart';

abstract class NextDispatcher {
  dynamic call(dynamic action) {}
}

class NextDispatcherMock extends Mock implements NextDispatcher {}
```
---

To prepare everything we can use the setUp function. The code in this function will run before each test in our main.

```dart
void main() {
  late AuthorizationMiddleware sut; //subject under testing
  late NextDispatcher next;
  late MockIUserNetworkService userNetworkService;
  late Store<AppState> store;

  //will run before each test
  setUp(() {
    userNetworkService = MockIUserNetworkService();
    next = mock.NextDispatcherMock();
    store = MockStore();
    sut = AuthorizationMiddleware(userNetworkService: userNetworkService);
    when(store.state).thenReturn(AppState.initial());
  });
}
```
To make preparations, which are needed only for a certain test, put the code in the test itself.

```dart
test('Authorization middleware - refresh token expired', () async {
  //Arrange
  final stubOperationFailureAction = OperationFailureAction(
      message: 'message', statusCode: HttpStatus.unauthorized);
});
```

## Define the actions

Add the actions required for the behavior to the test. In our case we call the middleware with mocked *store* and *next* and the prepared *OperationFailureAction*.

```dart
test('Authorization middleware - refresh token expired', () async {
  //Arrange
  final stubOperationFailureAction = OperationFailureAction(
      message: 'message', statusCode: HttpStatus.unauthorized);

  //Act
  await sut(store, stubOperationFailureAction, next);
});
```

## Define expected behavior

Now it's time to check the outcome, whether it meets our expectations.

For this, we would expect that the app forces us o log out. So the *LogOutAction* should be dispatched. 

Mockito package allows us to verify, whether and how many times our mock's functions were called. So we can check that our mocked store has dispatched exactly one LogOutAction.

```dart
test('Authorization middleware - refresh token expired', () async {
  //Arrange
  final stubOperationFailureAction = OperationFailureAction(
      message: 'message', statusCode: HttpStatus.unauthorized);

  //Act
  await sut(store, stubOperationFailureAction, next);

  //Assert
  verify(store.dispatch(predicate(
    (action) => action is LogOutAction,
  ))).called(1);
});
```
Regarding the regular objects, we can use flutter_test's default *expect* method.
## Summary
This part of the guide showed how to write unit tests with the help of flutter_test and mockito package. As an example we have written a test for AuthorizationMiddleware. To learn more see:

- [Unit testing for Flutter](https://docs.flutter.dev/cookbook/testing/unit/introduction)
- [Mocking dependencies using Mockito](https://docs.flutter.dev/cookbook/testing/unit/mocking)
- [Mockito package](https://pub.dev/packages/mockito)

## Other tests
- [Widget tests](WidgetTests.md)
- [Golden tests](GoldenTests.md)