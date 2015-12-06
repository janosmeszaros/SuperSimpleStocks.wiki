# Usage

As the assignment wasn't required a UI a console application has been created using Spring Shell. So after 
`mvn clean package`
has been run the application could be started with 
`java -jar janos.meszaros-1.0-SNAPSHOT.jar`.

## Commands
After the application has been started and the prompt is displayed you could use the `help` command to list all of the available commands.
Besides the built in ones, the followings have been added:
* index - Calculate the index for all of the shares!
* stock list - Print all of the available stocks
* stock price - Calculate price for the given stock
* stock ratio - Calculate P/E ratio for the given stock on the given price
* stock yield - Calculate dividend yield for the given stock on the given price
* trade add - Add the specified trade!
* trade list - Print all recorded trades

There are commands which are not require parameters, like `index` or `stock list` while others do. You can find out more for the given command with the `help _commandName_` command.

### Examples
* Trade booking. The format of the timestamp is: yyyy-MM-ddTHH:mm:ss
    * trade add --stockName POP --price 12.3 --quantity 12 --direction SELL --timestamp 2015-12-06T14:54:12
* Stock price calculation:
    * stock price --stockName POP
* Dividend yield calculation:
    * stock yield --stockName POP --price 1.23