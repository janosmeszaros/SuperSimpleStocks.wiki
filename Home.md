Welcome to the SuperSimpleStocks wiki!

## Requirements
* Provide working source code that will       
    * For a given stock, 
         * calculate the dividend yield
         * calculate the P/E Ratio
         * record a trade, with timestamp, quantity of shares, buy or sell indicator and price
         * Calculate Stock Price based on trades recorded in past 15 minutes
    * Calculate the GBCE All Share Index using the geometric mean of prices for all stocks

## Implementation
The implementation uses Maven as build management tool and Spring as an IoC container. 
The usage of the tool can be found on the Usage page.
At startup the application loads in some default Stock data which cannot be modified during runtime, although it can be easily extended by adding new tags to _src/main/resources/stocks.xml_.

### Note
The index calculation only takes into the account the trades which were booked in the past 15 minutes.