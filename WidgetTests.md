# Widget tests

- [Widget tests](#widget-tests)
  - [Choose a unit to test](#choose-a-unit-to-test)
  - [Choose a behavior to test](#choose-a-behavior-to-test)
  - [Define the necessary preparations](#define-the-necessary-preparations)
  - [Define the actions](#define-the-actions)
    - [Rendering widgets](#rendering-widgets)
    - [Interacting with widgets](#interacting-with-widgets)
    - [Finders](#finders)
  - [Define expected behavior](#define-expected-behavior)
  - [Localization](#localization)
  - [Summary](#summary)
  - [Other tests](#other-tests)


Widget tests are a type of unit test, where the target unit is a widget class. So before you jump in, I suggest you overview the [unit tests](UnitTests) section of the guide.

As mentioned in the [unit tests](UnitTests) section, we should follow these steps, when creating a test:

1. Choose a unit to test
2. Choose a behavior to test
3. Define the necessary preparations 
4. Define the actions 
5. Define expected behavior 

## Choose a unit to test
Let's write a test for one of the common widgets, namely [***StyledSwitch***](https://github.com/Starlight13/Logotime-Flutter/blob/master/lib/widget/common/forms/styled_switch.dart)

Now we'll create a file ***test/widget/common/styled_switch_test.dart***.

Create main function, in which we will soon write our tests and import the flutter_test package.

```dart
import 'package:flutter_test/flutter_test.dart';

void main() {
  //tests will go in here
}
```

## Choose a behavior to test

The test will check, whether tapping the switch will execute the function passed to the widget as **onChanged** parameter.

To make a widget test we have to use flutter_test's testWidget function, which accepts a description and a callback with the WidgetTester parameter.

```dart
void main() {
  testWidgets('Styled text field - on change calls the set action', 
    (tester) async {});
}
```

## Define the necessary preparations

In this case we only need to prepare a onChange function. Let's use [mocking](UnitTests#mocking) for this.

```dart
class OneParameterFunctionMock<T> extends Mock {
  void call(T? param);
}
```

Now create a function which accepts a *bool* as a parameter.

```dart
void main() {
  testWidgets('Styled text field - on change calls the set action',
    (tester) async {
    //Arrange
    final onChanged = OneParameterFunctionMock<bool>();
  });
}
```

## Define the actions

First we need to **render** our widget to be able to test it.

### Rendering widgets
For rendering widget we can use *WidgetTester*'s method *pumpWidget*. This function is asynchronous, so we need to use the *await* keyword.

```dart
await tester.pumpWidget(
    Directionality(
    textDirection: TextDirection.ltr,
    child: StyledSwitch(
      value: false,
      onChanged: onChanged,
    ),
  ),
);
```
> NOTE: as you can see we wrapped our widget into a Directionality widget. The reason is, that the StyledSwitch requires a Directionality widget ancestor to resolve the 'alignment' argument.

After we have pumped the widget we can call the `tester.pump()` to rebuild it. This is useful for working with Stateful widgets, as even calling *setState* won't rebuild the widget in the test environment.

There is another helpful method: `tester.pumpAndSettle()`. This will call `tester.pump()` repeatedly, until there are no frames scheduled. In other words, it will wait for the animation to complete. 

### Interacting with widgets

Now that the widget is rendered, we can finally interact with it.

The WidgetTester provides methods for entering text, tapping, and dragging: 
- `enterText(Finder finder, String text)` - give focus to the text field and replace the content with `text`.  
- `tap(Finder finder, {...})` - trigger pointer down + pointer up sequence at the center of the widget.
- `drag(Finder finder, Offset offset, {...})` - drag the given widget by the given offset, by starting a drag in the middle of the widget.

If any of the actions should update the widget, don't forget to *pump()* the tester to rebuild it.

For this test we need to tap on the newly created StyledSwitch. For this we can use the *WidgetTester*'s *tap* method.

As you may have noticed all hhe interaction methods require a *Finder* parameter. So that means, before interacting with our widget we firstt need to **find** it in the widget tree.

### Finders
To find a necessary widget in the widget tree we use *CommonFinder* class. It allows us to search for widget's according to set requirements.

The most frequently used methods are:
 - ```text(String text, {bool findRichText = false, bool skipOffstage = true})``` - search for Text, EditableText, and optionally RichText widgets containing string equal to the text argument
 - ```byWidget(Widget widget, {bool skipOffstage = true})``` - search for widgets whose current widget is the instance given by the argument.
 - ```byType(Type type, {bool skipOffstage = true})``` - search for widgets by searching for widgets with a particular type
 - ```byKey(Key key, {bool skipOffstage = true})```- search for widgets by searching for one with a particular Key.
 - ```byWidgetPredicate(WidgetPredicate predicate, {String? description, bool skipOffstage = true})``` - search for widgets using a widget predicate.

 Go to [CommonFinders class](https://api.flutter.dev/flutter/flutter_test/CommonFinders-class.html) documentation to find out more.

Using the WidgetTester's tap and CommonFinder's byType methods we can tap the newly created widget.

```dart
final finder = find.byType(StyledSwitch);
await tester.tap(finder);
```

So now out test looks like this:
```dart
testWidgets('Styled text field - on change calls the set action',
      (tester) async {
    //Arrange
    final onChanged = OneParameterFunctionMock<bool>();

    //Act
    await tester.pumpWidget(
      Directionality(
        textDirection: TextDirection.ltr,
        child: StyledSwitch(
          value: false,
          onChanged: onChanged,
        ),
      ),
    );
    final finder = find.byType(StyledSwitch);
    await tester.tap(finder);
});
```

## Define expected behavior

Now we need to check, that the onChanged function was called exactly once after tapping the switch. Because our function is a Mock we can do this by using mockito package's *verify* method.
```dart
verify(onChanged(any)).called(1);
```

The final test should look like this:

```dart
testWidgets('Styled text field - on change calls the set action',
    (tester) async {
    //Arrange
    final onChanged = OneParameterFunctionMock<bool>();

    //Act
    await tester.pumpWidget(
      Directionality(
        textDirection: TextDirection.ltr,
        child: StyledSwitch(
          value: false,
          onChanged: onChanged,
        ),
      ),
    );
    final finder = find.byType(StyledSwitch);
    await tester.tap(finder);

    //Assert
    verify(onChanged(any)).called(1);
});
```

## Localization
Some of the widgets require localization. 

A [LocalizationInjection](https://github.com/Starlight13/Logotime-Flutter/blob/master/test/widget/localization_injection.dart) widget was created exactly for this purpose. Just wrap a necessary widget with it and it will nest it in a MaterialApp with an English locale. 

## Summary
This part of the guide showed how to write widget tests. As an example we have written a test for StyledSwitch. To learn more see:

- [Widget testing for Flutter](https://docs.flutter.dev/cookbook/testing/widget/introduction)
- [Finding widgets](https://docs.flutter.dev/cookbook/testing/widget/finders)
- [Interacting with widgets during tests](https://docs.flutter.dev/cookbook/testing/widget/tap-drag)

## Other tests
- [Unit tests](UnitTests)
- [Golden tests](GoldenTests)