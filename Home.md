Welcome to the BMI_Calculator_Flutter wiki!
# Observations
- If we have a color property in a widget and widget also have decoration property than the color property needs to be put inside the decoration property of the widget or else gives _ERROR_
- If we want to use a default theme and we want to add some of our changes to it we can use copyWith() Method<br>
  Example: ThemeData.dark().copyWith()
- Const vs Final<br>
  * Both values on a variable cannot be changed later 
  * **Final** can be set only once but a Const Variable is a compile-time constant 
  * Const cant have access to anything at run time when your App is running, If there is something after the code has been compiled so we will have to use the final. Example:<br>
       const myconst = DateTime.Now() // **will not work error**<br>
       final myfinal = DateTime.Now() // **will work no error**<br>
- Whenever we add a dependency to pubspec.yaml file we need to stop the app and run it again to make it work properly
- Use of **Gesture Detector** instead of Button because FlatButton widget applies its own styling to the child widgets
- We use **keys** in the flutter to keep track of states of widgets.
- By using dedicated **constants** file for all the constants defined in the app And also Refactoring all the constants name to start with k And followed by Capital Letter we can find all constants in one go Including the Flutter Made Constants
- **MainAxisAlignment.center** helps us align components to the center of the axis in both Rows and Columns
- In the **Flutter inspector** by clicking on Platform we can toggle between IOS or Android to see how it display on both platforms without changing emulator.
