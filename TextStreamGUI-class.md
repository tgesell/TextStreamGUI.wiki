![image](https://user-images.githubusercontent.com/22522926/186981997-e57e12b7-fd12-4e72-a21f-6745d4326583.png)

**Constructing a TextStreamGUI object:**
<br>
     TextStreamGUI gui = new TextStreamGUI();<br>
     TextStreamGUI gui = new TextStreamGUI("Application Title");<br>
<br>
**Writing to the ConsolePanel:** <br>
     gui.out.println("Hello World!");<br>

**Reading from the ConsolePanel using Scanner:** <br>
     Scanner input = new Scananer(gui.in);<br>
     gui.out.println("Enter your age: ");<br>
     int age = input.nextInt();<br>
     input.nextLine();<br>
     gui.out.println("You entered an age of: " + age);<br>
<br>
**Clearing the ConsolePanel:** <br>
     gui.clear();<br>

You can also disable and enable console input, show a buttonPanel, and hide the buttonPanel.  See methods in the UML class diagram above.