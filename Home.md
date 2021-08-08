Welcome to the Dynamic Binance-Trading-Bot wiki!

Wiki will probably be a mess now but i will try my best to explain how things internally work every day.


TIMEDIFERENCE CONTEXT SWITCHING:
bot uses TIMEDIFERENCE from settings at start of session and uses DYNAMIC_MIN_MAX as a multiplier/divider
bot range calculation.

example:
TIMEDIFFERENCE: 15
DYNAMIC_MIN_MAX: 10
TD minimum 15/10 TD maximum 15*10 so range is 1.5 - 150 mins.
on each won trade bot will add % defined by DYNAMIC_WIN_LOSS_UP to current TD if dynamic state is UP
dynamic state for TD modifier changes to DOWN/UP on loss (depending if previous was UP or DOWN, aka it changes do opposite)
so when winning bot will go lower or higher with TD on every next trade, if lost it will change direction.
on top of that if there are 2 consecutive losses bot will do PIVOT in TIMEDIFFERENCE.
PIVOTING is like jumping to opposite side of TD spectrum, just imagine our center is 15 and left extreme is 1.5 and right is 150
so when 2 losses occur bot jumps from 1.5 (if it was there) to 150, or from 7.5 to 75 etc.
this is to counter consecutive loss effect on market crash and its more optimal way of searching best timeframe to trade in.

 

