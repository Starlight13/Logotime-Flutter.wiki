## Contents

- [Testing guide](#testing-guide)
  - [Intro](#intro)
  - [Folder structure](#folder-structure)
  - [Test structure](#test-structure)
- [Test types](#test-types)


# Testing guide
## Intro

This repository includes unit tests as well as widget tests. This guide will help you understand how the tests are written and should be able to write your own tests. So let's get started!

## Folder structure

All the tests are located in the ***test*** folder. The folder structure should resemble the ***lib*** folder structure.

All the tests' names should end with *'_test'* for Dart to recognize them as tests.

If the test requires a couple of files, they all should be wrapped in a folder.

*Example:*
```
lib
├── middleware
│   ├── authorization_middleware.dart
```

```
|-- test
|   |-- middleware
|   |   |-- authorization_middleware
|   |   |   |-- authorization_middleware_test.dart
|   |   |   `-- authorization_middleware_test.mocks.dart

```

## Test structure
It's best to follow ARRANGE-ACT-ASSERT pattern. It defines the order of operations:

1. Arrange: setting up the test. In case the test requires some object or special settings, it's the perfect time tto define all the necessary components.


2. Act: execute actions. Perform function calls or interactions to test the target behavior.


3. Assert: verify outcomes. After the *Act* step of the test, the target should have predicted behavior. In this step it's time to verify whether the target's behavior is acceptable.

*Example:*
```dart
test('Authorization Reducer - loader changed', () async {
    //Arrange
    final initialState = AuthorizationState.initial();
    final action = AuthorizationLoadingChanged(true);

    //Act
    final state = authorizationReducer(initialState, action);

    //Assert
    expect(state.isLoading, action.isLoading);
});
```

# Test types
The Logotime app testing includes:
  - [Unit tests](UnitTests.md)
  - [Widget tests](WidgetTests.md)
  - [Golden tests](GoldenTests.md)






















