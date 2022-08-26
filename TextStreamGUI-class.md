![image](https://user-images.githubusercontent.com/22522926/186981997-e57e12b7-fd12-4e72-a21f-6745d4326583.png)

**Constructing a TextStreamGUI object:**

     TextStreamGUI gui = new TextStreamGUI();
     TextStreamGUI gui = new TextStreamGUI("Application Title");

**Writing the ConsolePanel:**
     gui.out.println("Hello World!");

**Reading from the ConsolePanel using Scanner:**
     Scanner input = new Scananer(gui.in);
     gui.out.println("Enter your age: ");
     int age = input.nextInt();
     input.nextLine();
     gui.out.println("You entered an age of: " + age);

Clearing the ConsolePanel:
     gui.clear();