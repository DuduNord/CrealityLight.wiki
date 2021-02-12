Let's go then for an Attiny. I discovered the new ATTINY core that are very simple to programm, and in a quite goodpackage.
- No way to use a big arduino board here. 
- A SOIC package or nothing
- Enough pins for inputs and outputs
- Integrated oscillator

## Important points before starting :
The arduino does need to "communicate" with the PI, so it has to work at the same voltage : 3.3V. Why not using then the 3.3V from the PI ? 
Because of this, we have to take care about the power MOS : high voltage rating, to support some voltage spikes due to the relay, enough current for the LEDs, and a gate threshold low enough to work with a 3.3V.
> Some modifications could/should be planned. See the final page

Then i did the schematic in copy. And the layout. At the beggining, I had no clear idea about the final shape and how I would really integrate it. So I targetted something (too) small.
Everything has been done through a low cost Chinese PCB manufacturer, but anyone can do it locally. I selected this one because we can order both PCB and components from the online tool, at a very decent cost. 
> the EasyEDA files are also in copy if you want to reuse them. 