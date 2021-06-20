# The mod 'ROIData'

The mod created for the computer-based learning course was responsible for the external timing of the game, i.e., the start and end of the exercises. When a new game was loaded by the students, the time was automatically unpaused and then paused again when the predefined task end was reached. Meanwhile, the mod collected in-game data about the current state of the game. Each month (in-game), a serialized SaveDataModel was sent to a web interface where players could see the data and use it as a decision-making tool to check the impact of their decisions in the game world, such as machine runtime and region pollution. The web interface was also responsible for calculating a company value that was used to create competition between teams. At the end of each task, students were shown the overall score of all teams.

- ROIDataMod.cs: every month (in-game) the mod sends a serialized SaveDataModel to the web interface.

The model contains information about the current state of the game. This includes a timestamp, company value, demand coverage, credits, machine runtime, player balance, and average pollution. The following list gives an overview of the classes used to calculate each value:

- **CompanyValueCalculator.cs**: returns the current company value of the player.
- **DemandSatisfactionCalculator.cs**: calculates the monthly deviation of the quantity sold from the quantity demanded of all products sold by the player.
- **LoanCalculator.cs**: calculates whether it is possible for the player to repay his current loans without going bankrupt.
- **MachineUptimeCalculator.cs**: calculates the average machine uptime for all factories owned by the player.
- **PlayerBalanceCalculator.cs**: returns the player's current balance.
- **PollutionCalculator.cs**: provides various functions to evaluate the pollution of the player's regions and his actions to combat it.
- **TimeStampCalculator.cs**: provides the current date in the game.

### How to activate the mod?
1. go to C:\Programs (x86)\Steam\steamapps\common\RiseOfIndustry\Mods\ (if Steam is installed elsewhere: [Steam path]\steamapps\common\RiseOfIndustry\Mods\.
2. if there is no folder named "Mods", create the "Mods" folder in ...\common\RiseOfIndustry\.
3. put the unzipped folder 'ROIData' in the mods folder (in ROIData there is a folder called 'code' which contains the .dll for the mod).

See [https://github.com/rockymine/RoIModAndSaves](https://github.com/rockymine/RoIModAndSaves) to download the Mod used in the course of 2020 and [https://github.com/joscha999/ROIData](https://github.com/joscha999/ROIData) for the source code, in particular [this commit](https://github.com/joscha999/ROIData/tree/73eb01b4fe26b2e05add748b3dc67a1bf6969293/ROIData).