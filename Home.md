Welcome to the TextStreamGUI wiki!
<table><tr><td width=75%>
<img src="https://user-images.githubusercontent.com/22522926/186327527-1bdb5e11-5a3e-4ee2-98c2-db4ec5085fb9.png" width=100%>
</td>
<td>
You can find the latest release here on github.  Goto Code.  Click on Releases.
Or just follow this link: <a href="https://github.com/tgesell/TextStreamGUI/releases">https://github.com/tgesell/TextStreamGUI/releases</a>
</td>
</tr>

A TextStreamGUI object has two major GUI components - a **Console Panel** (on the right), and a **Button Panel** (on the left).<br><br>
A TextStreamGUI object also has two Streams, a blocking input stream that can be utilized similarly to System.in: **TextStreamGUI.in** 
and an output stream that can be utilized similarly to System.out: **TextStreamGUI.out**.<br><br>
Typing into the TextArea at the bottom of the Console Window and hitting enter, puts the entered text into the input stream.<br>
Making button selections in the Button Panel's ButtonModule, and then clicking the main submit button at the bottom, puts text related to the selection into the same input stream.<br>
The text can be read out of the input stream using Scanner, or any other object that you would use to read an inputStream like System.in<br>

