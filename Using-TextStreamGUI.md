If you download the latest TextStreamGUI release (the most recent version of the TextStreamGUI.jar file), and double click on it, it will run a very small example app created using TextStreamGUI.  

To use it in your code, you will need to add that latest release of the .jar file to your coding project.  Usually this is done through your IDE (IntelliJ, BlueJ, Eclipse, etc.) 

Once you have done that, here is some sample code for an app that converts between units:

```
import java.util.Scanner;
import com.timgesell.textstreamgui.*;
/**
 * This class implements an app that converts between units of measurement.
 *  The user selects from a set of supported conversions.
 *  They type in the first unit of measurement.
 *  The converted unit of measurement is calculated and displayed.
 *  This class demonstrates the use of TextStreamGUI and component classes.
 *  Namely, it swaps out the ButtonPanel's default ButtonModule, with a new SingleSelectOptionModule.
 *  This allows the user to choose a RadioButton selection to choose the conversion that they want to perform.
 *
 * @author Tim Gesell
 * @version 08/23/2022
 */
public class ConversionApp
{
    public static void main(String[] args)
    {
        TextStreamGUI gui = new TextStreamGUI("Conversion App");
        Scanner keyboard = new Scanner(gui.in);

        SingleSelectOptionModule buttons = new SingleSelectOptionModule(
                "Conversion Selection", "Celsius to Fahrenheit", "Fahrenheit to Celsius", "Feet to Meters",
                "Meters to Feet", "Ounces to Milliliters", "Milliliters to Ounces",
                "EXIT");

        gui.getButtonPanel().setButtonModule(buttons);
        gui.showButtonPanel();

        String selection = keyboard.nextLine();

        double input = 0.0;
        while (!selection.equals("EXIT"))
        {
            gui.hideButtonPanel();
            if (selection.equals("Celsius to Fahrenheit"))
            {
                gui.out.println("Enter Celsius: ");
                input = keyboard.nextDouble();
                keyboard.nextLine();
                double fahrenheit = input * (9.0 / 5.0) + 32;
                gui.out.println(input + " degrees celsius is " + fahrenheit + " degrees fahrenheit");
            }
            if (selection.equals("Fahrenheit to Celsius"))
            {
                gui.out.println("Enter Fahrenheit: ");
                input = keyboard.nextDouble();
                keyboard.nextLine();
                // add calculation and output for this conversion here
            }
            // add additional if statments for the remaining conversions here
            gui.showButtonPanel();
            selection = keyboard.nextLine();
        }
        System.exit(1);
    }
}
```