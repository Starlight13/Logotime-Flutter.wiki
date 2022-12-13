# Golden tests

Golden tests include special mather compares your widget with an image file and expects that it looks the same.
This help avoid accidental regression, when changing some bits of the code.

Golden tests are a type of widget test, so itt mey be beneficial to first read the [widget tests](WidgetTests.md) section of the guide.

## Making a golden test

As an example, let's check that the [start screen](https://github.com/Starlight13/Logotime-Flutter/blob/master/lib/widget/start/start_widget.dart) looks as we expect it to.

To do this, we create a ***test/widget/start/start_widget_test.dart*** file with the following code.

```dart
void main() {
  final onLogInPressed = FunctionMock();
  final onCreateOrganisationPressed = FunctionMock();

  final viewModel = StartViewModel((viewModel) => viewModel
    ..onLogInPressed = onLogInPressed
    ..onCreateOrganisationPressed = onCreateOrganisationPressed);

  testWidgets('Start widget - golden test', (tester) async {
    //Act
    await tester.pumpWidget(
        LocalizationsInjection(child: StartWidget(viewModel: viewModel)));

    //Assert
    await expectLater(
        find.byType(StartWidget), matchesGoldenFile('goldens/start.png'));
  });
}
```

> **NOTE:** In case you don't understand the *Act* step of the code, you should consult [widget tests](WidgetTests.md#define-the-actions) section of the guide.

The code outside our testWidgets function just serves to create a viewModel to pass to our Start widget, so we will skip this part.

What's interesting, is the *Assert* portion of the test.

```dart
await expectLater(find.byType(StartWidget), matchesGoldenFile('goldens/start.png'));
```

Using the *matchesGoldenFile* matcher is what makes this widget test "Golden". We provide a path to a golden image of the widget, so that the matcher can compare our actual widget to the image.

When using the *matchesGoldenFile* we also need to use the *await expectLater* method instead of just *expect*, because *matchesGoldenFile* is an asynchronous matcher.

## Generating goldens

To generate/update goldens you need to run the `flutter test` command with the `--update-goldens argument`. So the full command looks like this:

`flutter test --update-goldens`

Of course, if you need to generate/update goldens for only one test, you should go with this command:

`flutter test --update-goldens <PATH_TO_TEST_FILE>`

This will create a new goldens or update existing ones. For the [previous test](#making-a-golden-test), we got a golden like this:

![Golden test](images/start.png)

### VS Code configuration
If you are using VS Code as you IDE, you can add the launch configuration to easily run the `flutter test --update-goldens` command.

Just create a ***.vscode/launch.json*** file and add the following code:
```json
{
    "version": "0.2.0",
    "configurations": [
      {
        "name": "Golden",
        "request": "launch",
        "type": "dart",
        "codeLens": {
          "for": ["run-test", "run-test-file"]
        },
        "args": ["--update-goldens"]
      }
    ]
  }
```
This will make a new 'Golden' prompt appear above your tests:

![Golden prompt](images/golden_prompt.png)

## Multiple Golden tests

Sometimes the widget may have a couple of looks depending on it's state or passed parameters. 

To create a golden test to check all those states we can utilize the [golden_toolkit](https://pub.dev/packages/golden_toolkit) package.

Let's create a golden test, to check that the StyledSwitch looks as expected in all it's states.

When making the test with golden_toolkit we use the *testGoldens*, which is quite similar to our *testWidgets*.

```dart
testGoldens('Styled switch - golden test for true/false state',
      (tester) async {});
```

What makes golden_toolkit package great, is that you can organize multiple goldens in a grid or in column. For this example we'll use a column.

```dart
testGoldens('Styled switch - golden test for true/false state',
  (tester) async {
  //Arrange
  final builder = GoldenBuilder.column()
    ..addScenario(
    'False',
    StyledSwitch(
        value: false,
        onChanged: OneParameterFunctionMock<bool>(),
    ),
    )
    ..addScenario(
    'True',
    StyledSwitch(
        value: true,
        onChanged: OneParameterFunctionMock<bool>(),
    ),
    );
});
```

As you can see we create a *GoldenBuilder* with `GoldenBuilder.column()` and start adding different scenarios. For each scenario we add a scenario description and create a *StyledSwitch* with appropriate parameters.

Next we pump our builder:

```dart
//Act
await tester.pumpWidgetBuilder(builder.build());
```

And finally we can compare it to our golden. For this we use golden_toolkit's *screenMatchesGolden*:

```dart
//Assert
await screenMatchesGolden(tester, 'styled_switch_states_column');
```

The complete test should look like this:
```dart
testGoldens('Styled switch - golden test for true/false state',
  (tester) async {
  //Arrange
  final builder = GoldenBuilder.column()
    ..addScenario(
      'False',
      StyledSwitch(
        value: false,
        onChanged: OneParameterFunctionMock<bool>(),
      ),
    )
    ..addScenario(
      'True',
      StyledSwitch(
        value: true,
        onChanged: OneParameterFunctionMock<bool>(),
      ),
    );

  //Act
  await tester.pumpWidgetBuilder(builder.build());

  //Assert
  await screenMatchesGolden(tester, 'styled_switch_states_column');
});
```

And here is the generated golden for this test:
![Styled Switch Golden](images/styled_switch_states_column.png)

## Summary

This part of the guide showed how to write golden test with the help of flutter_test and golden_toolkit package. As an example we have written a test for AuthorizationMiddleware. To learn more see:

- [Flutter: Golden tests — compare Widgets with Snapshots](https://medium.com/flutter-community/flutter-golden-tests-compare-widgets-with-snapshots-27f83f266cea)
- [Golden toolkit package](https://pub.dev/packages/golden_toolkit)

## Other tests
- [Unit tests](UnitTests.md)
- [Widget tests](WidgetTests.md)
