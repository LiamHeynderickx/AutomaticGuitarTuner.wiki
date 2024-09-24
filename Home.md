# Welcome to the AutomaticGuitarTuner wiki!


# Project Proposal
The aim of this project is to create an automatic guitar tuner for musicians. This is to be accomplished using a Raspberry Pi programmed in Python, featuring a user interface developed in Java. The tuner will take input from the notes of the six starting strings, wherein the device will evaluate whether or not that  string is in or out of tune. The motor will then adjust the tuning knobs up or down until the right frequency is achieved.

# Basic Project Illustration
The hardware we will be using to create this device will be a microphone, 2 Raspberry Pi’s, a PCB and a computer with our Java application installed on it. This hardware will be used to receive the sound input from the strings of the guitar, process this sound and then activate the motor to adjust the tension in the string until the guitar is in tune.

A general diagram of how the hardware of this device will be configured can be seen below:


![content](https://github.com/user-attachments/assets/41ae11cc-4790-4d54-ab32-b6db1537e2c1)

Figure 1: Diagram of Guitar Tuner hardware Layout.

![content](https://github.com/user-attachments/assets/c48b4bac-0b74-4e57-bd2c-a273f5d9d134)

Figure 2: How the device will be used by the user and how it will connect to the guitar.

This device can then be divided into 2 halves, the sound input side and the motor side. The sound input side will consist of the microphone and the raspberry pi. These devices will detect the pitch of the string and will be used to determine whether the string needs to be tuned up or down. The motor side will then be used to turn the tuning knob, changing the pitch of the string.

# Customer details

This device is intended for use by guitar players who require or prefer external aid when it comes to tuning their devices. Additional features may be added so the device is compatible with other string instruments.

# Requirements

## What needs to be measured ?

The sound (specifically the pitch of the strings) made by a guitar is what will be measured by this device. This will be done by using a microphone that either connects directly to the Raspberry pi or one on a PCB. The sound will then be processed by the raspberry pi to determine the pitch of the string.

## What needs to be controlled ?

The actuator of this system, the motor used to turn the tuning knobs, is what needs to be controlled. This will be done by determining if the pitch of the string played is higher or lower than a specified range (dependent on the desired note). Once this is determined, the motor will then adjust the tuning knob up or down until the guitar is in tune. Thus, in general the pitch of the guitar string is what we intend to control by making use of a motor.

## What needs to be visualized ?

The application side of the device (Java application) will then be used to both visualize the tuning process and to allow the user to choose different tuning standards and even different string instruments. Visualization in the app will be done using a meter that shows whether the pitch of the string is too low or high relative to the desired note. Along with this the tuning process can be visualized using LEDs on the PCB that show red when the string is out of tune and green when it is in tune.


# Functions

1. Use Java app to determine whether the tuning is accurate or not. 
2. Check the intonation and corresponding strings through the client 
3. Check which strings are tuned through the client 
4. Choose different instruments for tuning (optional)
5. Change client theme and background (optional)

# Conceptual design of accompanying Java Application

<img width="443" alt="content2" src="https://github.com/user-attachments/assets/05a5ef7c-601a-45ee-bdce-5dbc5dcf36df">


# Electronic Components
In this section the hardware used in the project is explained.

## Block Diagram detailing an overview of the hardware used
![content](https://github.com/user-attachments/assets/6eb6aa13-2348-487e-83ff-1f1eeb1b6a0d)

# The Microphone Input
For this project we made use of an electret microphone as the audio input. The input of the microphone is analog input, as well as the signal after the low-pass filter and the pre-amp, so we need an analog-to-digital converter to convert the analog signal into the digital signal. This allows us to use a raspberry pi to process the signal. We use channel 0 to get the input and get the clock signal from the GPIO11 pin. We then transfer data through GPIO9 and GPIO10. There are some statements about the adc that can be seen in the python code.

as can be seen from the block diagram, the microphone input consists of two main sections (the input and preamp and filtering sections). The circuitry of the total process can be seen below. We have also included the multisim file for this filter.
![content](https://github.com/user-attachments/assets/0aba74ce-616b-4c0e-835b-6c7923d1db27)
![content](https://github.com/user-attachments/assets/fb23b869-8da5-4fcf-b50e-31575b457044)
![content](https://github.com/user-attachments/assets/1b6c7254-547e-4cbd-9fa6-e7d94358db35)

In the above circuit, C8 refers to C1 of the transfer function and C7 refers to C2. The Buffer is used to isolate the two filtering stages and to reduce noise in the circuit. The high input impedance of the buffer is very high, meaning it draws almost no current and thus avoids disturbing the input signal. The output of the buffer then has a low input impedance, allowing the sallen key filter to draw current as well as receive an undisturbed input signal.

![content](https://github.com/user-attachments/assets/d38d7dca-041b-4fee-b2ed-b3a0578203f5)
![content](https://github.com/user-attachments/assets/23fb16b3-4dac-4824-8af8-f68fbdce1285)
![content](https://github.com/user-attachments/assets/0579c7fe-7b39-4b29-8dd2-0f8e330b0153)

## PCB Design
For increased accuracy of the hardware, we built a custom PCB for all the circuitry seen above. The files for this design can be seen in the project files.

## Multisim Files 
See project files.


## Circuits and testing

Here we will show both the circuitry for both the microphone input and the servo motor. The PreAmp and LowPassFilter Final file contains the multisim file for our pre amplifier and low pass filter for the electret microphone. The mp4 video shows the functioning of the servo motor which is part of the output of our device.

For the testing of our microphone circuit we have added a drawing of the adc circuit and the code we are using to to process our input data. Along with this we have added the results of tests done with the filter and without the filter all contained in a csv file. The tests were done with different audio frequencies played through a cellphone. The output we received from the circuit is not correct and the filter is not working the way we would like it to. We suspect 2 main reasons for this. Firstly, the filter we are using is a 1st order filter so it will not filter the frequencies close to 83hz (our target frequency) well enough. Secondly the filter we used was based of a filter that had a 15V to -15V voltage supply, whereas ours only has a 3.3V to 0V supply. The filter we based our design off can be found here https://www.circuitbasics.com/audio-filters/ . We will be doing more testing with our current filter and will also be looking at alternatives.

Component List for Input Circuit (Pre Amp and Filter):

resistors:
1k x1
1.33k x2
10k x1
22k x1
47k x1
100k x3

1uF capacitors x4

MCP601 x2

We have also included a zip file with all our failed filter attempts called electronics_Designs_forProcess to show the design process of our input system.

The images attached show a diagram of the adc as well as images of the whole input circuit and adc built on a breadboard.
![content](https://github.com/user-attachments/assets/ef47c9d9-c8a2-4cdf-b6f4-9a78574ea9dd)
![content](https://github.com/user-attachments/assets/89b56a70-21d4-460a-bdd1-65a7a4bf889c)
![content](https://github.com/user-attachments/assets/119bf62c-2f32-4905-bc2e-b6a204bae72d)


# Software

## UML Diagram of Java Application
![content](https://github.com/user-attachments/assets/7798fe44-af2b-470e-84aa-f781d158e739)
Here is the UML diagram of our Group. The main Frame is the GuitarTunerApp(GTA). When you fisrt enter it, the GTA will set the LoginUI visible and if the user press the neveruse botton it will turn to the registration page and make the datastore into the database. When you have a account you can login in into the GTA, and it is the page to choose the strings you want to tune. After choosing, you will enter the SmoothTunerGUI, this will contains a TunerPanel which will display the frequency and the pointer will point at the frequency. There is a button which can see all your information in a new frame and you can change your password in this frame.

## ERD of Accompanying Database
The database consist of one table that holds the login information of everyone that registers for our application. The id is the primary key. Then we have the e-mail, password, firstname, lastname and gender. These are strings and cannot be null. There are no secondary keys because we don't have more than one table.

If we had more time we would have added another table that holds frequency and a preferred string for every user


## Screenshots of final application

<img width="585" alt="content" src="https://github.com/user-attachments/assets/153a3d3b-559f-412a-a680-aff4fa86d098">
<img width="596" alt="content2" src="https://github.com/user-attachments/assets/f99d2084-584a-4da7-8770-80fa4bb5670f">
<img width="593" alt="content3" src="https://github.com/user-attachments/assets/f381bb90-74b0-46c1-8a1a-39f611a3dcee">
<img width="586" alt="content4" src="https://github.com/user-attachments/assets/6bc32ed7-b230-4ed6-bd2b-dc94fc08c723">
<img width="589" alt="content5" src="https://github.com/user-attachments/assets/6d1cf2ec-f337-47a2-8b68-c9620497158a">

## Some Interesting Code Snippets

### Code used for adding the user information to the database
<img width="417" alt="content" src="https://github.com/user-attachments/assets/68b8044a-729a-44b5-8a10-d3743b75500a">

### Spinning Pointer
<img width="441" alt="content" src="https://github.com/user-attachments/assets/c64c68d4-8180-4bd6-a60e-a0a7a5eada23">

This is how to make the dashboard by Java Swing also make the pointer to spin, there is more code related it but I do not show it here.

### Sql statements used on remote database
Code on API (database)

INSERT INTO login(`e-mail`,password,firstName,lastName,gender) VALUES(:email, :password, :firstname, :lastname, :gender)

//this code is to insert data into the database and it is called in the register page.

select * from login WHERE `e-mail` = :v

//this code is to find all the information by email and display in the user information page

SELECT * FROM login WHERE `e-mail` = :v AND password = :i

//this code is to check whether the password and email match

UPDATE login 
SET password = :pass 
WHERE `e-mail` = :useremail;

//this code is for change the password


# Java Code

To establish a connection with the Pi and run the desired python program from our Java App, we used a SSH connection to connect the Java App to the Pi. With the SSH we can connect to the Raspberry Pi and execute a python script on this server. The following Method is how this was achieved:

public void startSSHAndRunPython() {
        int sshPort = 22; // Default SSH port

        try {
            JSch jsch = new JSch();
            Session session = jsch.getSession(user, host, sshPort);
            session.setPassword(password);

            java.util.Properties config = new java.util.Properties();
            config.put("StrictHostKeyChecking", "no");
            session.setConfig(config);

            session.connect();

            ChannelExec channel = (ChannelExec) session.openChannel("exec");
            channel.setCommand("python3 " + pythonScriptPath);

            channel.connect();
            
            Thread.sleep(2000);
            channel.disconnect();
            session.disconnect();
        } catch (Exception e) {
            e.printStackTrace();
        }
    }

language-text


Data Stream from Python Socket

Once SSH connection is made, a method is then used to connect to the Python Server to receive the frequency from the python script. This method is called startClient(), and implements Threads and Streams. The use of Threads was necessary to receive data while updating the GUI, as a loop was required to keep the Socket connection. This meant there would be an issue with the GUI refreshing with every updated frequency value, as such a Thread was needed to run the GUI and python script Asynchronously. As for the Stream, this was utilized to receive data from the python code easily. Once properly tuned or canceled, the Thread for the frequency input would be ended using the stopClient() method. It was important that two way communication between the python code and java code was possible, as instructions from both codes would be needed to execute our vision for the tuner properly. Below is the code for the two methods:

public void startClient(double desiredFrequency) {
        if (executor == null || executor.isShutdown()) {
            executor = Executors.newSingleThreadExecutor(); // this runs our data collection as a separate thread to main GUI thread
            //executor now runs asynchronously to GUI thread but updates frequency data via stream
            executor.submit(() -> {
                //submit just activates executor Thread
                try (Socket socket = new Socket(host, port);
                     BufferedReader in = new BufferedReader(new InputStreamReader(socket.getInputStream())); //our input stream
                     PrintWriter out = new PrintWriter(socket.getOutputStream(), true)) {

                    out.println(desiredFrequency);

                    String fromServer;
                    int correctFrequencyCounter = 0; // Counter for "done" frequencies
                    while ((fromServer = in.readLine()) != null) {
                        if ("done".equals(fromServer)) {
                            displayFrequency.setText("Success");
                            Clicked = true;
                            StartBotton.setBackground(Color.GREEN);
                            StartBotton.setText("Tune");
                            break;
                        }
                        if (Thread.currentThread().isInterrupted()) {
                            // Clean up and break the loop
                            break;
                        }

                        // Use the frequency (or "done" notification) as before
                        String finalFromServer = fromServer;
                        SwingUtilities.invokeLater(() -> {
                            System.out.println("Frequency: " + finalFromServer);
                            setCurrentFreq(Double.parseDouble(finalFromServer.replace("done", "0"))); // Handle "done"
                            setTargetValue(Double.parseDouble(finalFromServer.replace("done", "0"))); // Handle "done"
                            displayFrequency.setText(finalFromServer + " Hz");
                            double doubleNum = Double.parseDouble(finalFromServer);
                            int intNum = (int) doubleNum;
                            if (target-5<intNum&&intNum<target+5)
                            {
                                displayFrequency.setForeground(Color.GREEN);
                                displayFrequency.setText(finalFromServer + " Hz");
                            }
                            else {
                                displayFrequency.setForeground(Color.RED);
                                displayFrequency.setText(finalFromServer + " Hz");
                            }
                        });
                    }
                } catch (IOException e) {
                    SwingUtilities.invokeLater(() -> {
                        System.out.println("Client exception: " + e.getMessage());
                        e.printStackTrace();
                    });
                } finally {
                    executor.shutdownNow();
                    executor = null;
                }
            });
        }
    }
    public void stopClient() {
        if (executor != null) {
            try {
                if (out != null) {
                    out.println("shutdown"); // Send "shutdown" command to server
                    out.flush(); // Ensure the command is sent immediately
                    out.close(); // Close the PrintWriter
                }
                // It's safe to attempt to close the socket even if it's already closed
                if (socket != null) {
                    socket.close(); // Close the socket
                }
            } catch (IOException e) {
                e.printStackTrace();
            } finally {
                executor.shutdownNow(); // Attempt to stop all tasks
                executor = null;
                try {
                    if (!executor.awaitTermination(5, TimeUnit.SECONDS)) {
                        System.out.println("Executor did not terminate in the specified time.");
                        // List running tasks and other application-specific cleanup.
                    }
                } catch (InterruptedException ie) {
                    // Re-assert the thread's interrupted status
                    Thread.currentThread().interrupt();
                }
            }
        }
    }

language-text

## Build up the App

Design the all the component
Put all the component in the correct layout (GUI designer)
Add action-listener for the component
Make requests to/ read from  the database

the main code contain many class for the different frame, there are more detail in the UML diagram. The key point is how to build the layout and also how to make the dashboard to spin related to the Java input through the Java swing also. Also in order to make the frame more intuitive to understand, we use the GUI designer to design the layout of the frame. Moreover, for connecting the database, we manage to insert and change the data from the database, also we can check whether the login password is correct from the database.


# Activating the RaspberryPi
import com.jcraft.jsch.JSch;
import com.jcraft.jsch.Session;
import com.jcraft.jsch.ChannelExec;
import java.io.BufferedReader;
import java.io.IOException;
import java.io.InputStreamReader;
import java.io.PrintWriter;
import java.net.Socket;

public class ActivatePy {
    private String host;
    private int port;
    private String user;
    private String password;
    private String pythonScriptPath;

    public ActivatePy(String host, int port, String user, String password, String pythonScriptPath) {
        this.host = host;
        this.port = port;
        this.user = user;
        this.password = password;
        this.pythonScriptPath = pythonScriptPath;
    }

    public void startSSHAndRunPython() {
        int sshPort = 22; // Default SSH port

        try {
            JSch jsch = new JSch();
            Session session = jsch.getSession(user, host, sshPort);
            session.setPassword(password);

            java.util.Properties config = new java.util.Properties();
            config.put("StrictHostKeyChecking", "no");
            session.setConfig(config);

            session.connect();

            ChannelExec channel = (ChannelExec) session.openChannel("exec");
            channel.setCommand("python3 " + pythonScriptPath);

            channel.connect();

            // Give the Python script some time to start up and begin listening
            //could maybe change
            Thread.sleep(5000);

            channel.disconnect();
            session.disconnect();
        } catch (Exception e) {
            e.printStackTrace();
        }
    }

    public void startClient() {
        try (Socket socket = new Socket(host, port);
             BufferedReader in = new BufferedReader(new InputStreamReader(socket.getInputStream()));
             PrintWriter out = new PrintWriter(socket.getOutputStream(), true)) {

            String fromServer;
            while ((fromServer = in.readLine()) != null) {
                System.out.println("Frequency: " + fromServer);
            }
        } catch (IOException e) {
            System.out.println("Client exception: " + e.getMessage());
            e.printStackTrace();
        }
    }

    public static void main(String[] args) {
        String host = "192.168.137.67"; // Raspberry Pi's IP
        int port = 12345;
        String user = "student";
        String password = "student"; // Use SSH keys for better security in production
        String pythonScriptPath = "/home/student/IB2/active/signalprocsocket.py";

        ActivatePy activator = new ActivatePy(host, port, user, password, pythonScriptPath);

        // Start the Python script via SSH first
        activator.startSSHAndRunPython();

        // Then start the client socket to listen for the data
        activator.startClient();
    }
}


# Python Code



Here is the Python code present within the project, presented step by step in order of development.

## Code to detect Frequency (signalprocess.py):
This is the complete python code made that allows us to accurately collect the reading of a Frequency at one instance. It returns only one value of Frequency. This was achieved using the MCP3008 and numpy libraries. The MCP3008 (our ADC)  receives input as voltages (analog input) which is then converted to digital values, which is then stored into an Array voltage_samples[]. The analog data is sampled continuously until it reached a set number of samples. FFT(Fast Fourier Transform) is then performed on this array using the numpy library, and the peak magnitude collected provides the dominant Frequency, which is the desired value.


    
## Loop of signalprocess.py to create Data Stream for Application (signalprocloop.py)
To create a continuous collection of Frequencies so that the motor could turn the Guitar knobs accordingly with Frequency, I would need to loop the existing code. This was achieved with a simple while loop.
    
## Create Socket Connection to Stream Data from Python to Java Class (signcalprocsocket.py)
With this code the collected and converted digital values are being streamed to the java app. To do this we make a connection between the python code's readings and the Java Class. This is done using a Socket connection. It sets up a TCP server that listens for incoming connections on a specified host and port. This host is 0.0.0.0 and the port 12345. This combination ensures that the server accepts connections from any available network interface on the Raspberry Pi. The host 0.0.0.0 represents all available interfaces. Once the connection is made, the readings from the Frequency detection is being send over the TCP connection to the Java App.

The final code containing all the previous procedures is presented as the following code:

[FinalPython.txt](https://github.com/user-attachments/files/17116969/FinalPython.txt)


# Images of Our Final Design

![content](https://github.com/user-attachments/assets/6dedc134-8ac4-484c-9198-5ec11f485b0d)
![content](https://github.com/user-attachments/assets/e9a5750e-149b-4dbc-985a-8576903c9be9)
![content](https://github.com/user-attachments/assets/7a506576-4230-4517-92c6-769ffa2b5f5a)
