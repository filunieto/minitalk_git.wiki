# Intro

 > The purpose of this project is to code a small data exchange program using Unix signals.

 Create a communication program - in C - in the form of a **client and server**. The server is the first one to be launched, having to display its PID after. The client will take as parameters the server **PID** and the **string** to be sent. Once the string has been received by the server, this one should display it.

 This communication should only be done using Unix signals. Only two signals can be used **SIGUSR1** and **SIGUSR2**. The executable files are named client and server.


 **Functions used in C:**

 * write
 * [signal](https://github.com/mlanca-c/Minitalk/wiki/Used-Functions#signal)
 * [sigemptyset](https://github.com/mlanca-c/Minitalk/wiki/Used-Functions#sigemptyset)
 * [sigaddset](https://github.com/mlanca-c/Minitalk/wiki/Used-Functions#sigaddset)
 * [sigaction](https://github.com/mlanca-c/Minitalk/wiki/Used-Functions#sigaction)
 * [kill](https://github.com/mlanca-c/Minitalk/wiki/Used-Functions#kill)
 * [getpid](https://github.com/mlanca-c/Minitalk/wiki/Used-Functions#getpid)
 * malloc
 * free
 * [pause](https://github.com/mlanca-c/Minitalk/wiki/Used-Functions#pause)
 * [sleep](https://github.com/mlanca-c/Minitalk/wiki/Used-Functions#sleep)
 * [usleep](https://github.com/mlanca-c/Minitalk/wiki/Used-Functions#usleep)
 * exit
