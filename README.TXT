 1.the app is a game which makes you start outside a university
 it accept go help quit
 the commad go givres u direction with a secend command which are dirction 
 4 rooms in the scenario
 2.public class Game;creates an app where the game is being played
 public Game();creates parser and declare the class createsroom and describes the location of each room
 public void play();run the commands
 private void printWelcome();print words when u start the game
 private boolean processCommand(Command command) ;helps u move from room to room checking if the command has a second word
 private void printHelp() ;print value went command help is entered
 private void goRoom(Command command);Try to go in one direction. If there is an exit, enter the new room, otherwise print an error message.
 private boolean quit(Command command) ; leaves the game