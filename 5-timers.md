## timers
With the build-in timers we can schedule switching of the lamp. For each timer we can set the desired brightnes it should switch. This opens the possibility to have for instance a very energy efficient nightlight.


## setting the timers
In the relevant webui you can set 4 timers. You can choose wich timer you want to edit in the menu on top of the page. You can enable or disable the timer by checking the active checkbox. When you are done editing, click the save button. Then, the timer is saved and re-calculated. If it should be on, according to the timer, the lamp goes on now.<br><br>
<br><br>

## overlapping
If timers overlap, the behaviour is as follows: The timers will wait politely for their turn. Only when the current timer is finished, the next one can turn on. The rule of tumb is that as long as a timer switched on, no other timer can overrule that. In general it is better not to overlap too much, especially when there is a new day transition involved. It may result in unexpected behaviour. Please read below.

## timer calulation
When the day overflows, the timers are recalculated for the new day. A timer that eventually has switched-on at that moment is only calculated when it has finished. You have to keep this in mind when scheduling with overlaps. P.e you set a timer[a]  that should switch on at 23:50. When at that moment another timer has switched on and keeps on until 00:10 after midnight, then timer[a] is recalculated at midnight ( because it has not switched on at that moment) and so its switchOnTime changes to the new day. This would mean that it will never switches on.  

## tips
1.  In the page 'system' you can view the time of sunrise and sunset for the current day. When you switch on 10 minutes after sunset, the lamp goes on when it is realy getting dark. This is very convenient for a garden light.<br>
2.  Set the timers such that they are not conflicting. This has not been thoroughly tested and may lead to unexpected behaviour. 
3. In the journal you can see when timers switch the lamp and when they are calculated.<br><br>
![timers](https://github.com/user-attachments/assets/9f51ed4a-0686-48b5-8fb4-3b984b8297d2)

