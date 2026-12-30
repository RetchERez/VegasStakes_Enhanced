# Vegas Stakes Enhanced v1.0

By RetchERezzed

> IPS patch for Vegas Stakes on SNES with revised casino events, safer event values, Friend-event polish, and player-name display fixes

**[Download the latest version](https://github.com/RetchERez/VegasStakes_Enhanced/releases/latest)**

Patch type:  
IPS patch for a clean, unheadered Vegas Stakes USA ROM

ROM verification:  
Clean ROM CRC32: 03A0E935  
Patched ROM CRC32: 6332A97E

Release goal:  
A polished v1.0 enhancement focused on livelier casino events, safer event values, improved event wording, and cleaner player-name display

Included files:  
VegasStakes_Enhanced_v10.ips  
readme.txt

Main improvements:  
Expanded and revised casino event text  
Improved delayed/casino-specific event wording  
Improved side-pool event wording across casinos  
Improved Friend-event personality within the safe existing display structure  
Fixed event-name spacing so @0 dialogue renders like Mr. RETCH or Ms. RETCH  
Kept friend-list names unchanged, such as Mr.Cliff and Ms.Maria  
Fixed oversized money-value bugs from signed 16-bit event amounts  
Validated active custom/enhanced display rows against the 20-character row limit  
Validated Friend-event rows against the 20-character row limit  
Validated IPS record order and overlap safety

Friend-event note:  
Friend events were polished conservatively for v1.0 final  
No new multi-page Friend-event code injection was added  
This avoids risking event-flow breaks late in the release pass

Install:  
Apply VegasStakes_Enhanced_v10.ips to a clean, unheadered Vegas Stakes USA ROM  
Do not apply this patch on top of another patched ROM

## Legal

Patch only. You need your own copy of the game; no ROM is included. See [LEGAL.md](LEGAL.md).

\*AI-Directed by Retch
