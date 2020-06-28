Welcome to the BMI_Calculator_Flutter wiki!
# Observations

- Const vs Final<br>
  * Both values on variable cannot be changed later 
  * **Final** can be set only once but a Const Variable is a compile-time constant 
  * Const cant have access to anything at run time when your App is running, If there is something after the code has been compiled so we will have to use the final. Example:<br>
       const myconst = DateTime.Now() // **will not work error**<br>
       final myfinal = DateTime.Now() // **will work no error**<br>
