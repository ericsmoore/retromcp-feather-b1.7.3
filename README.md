# RetroMCP with Feather

My attempt to set up Minecraft Beta 1.7.3 jar modding with
decent mappings. Has not been tested much.

At the moment, only recompiles without errors on the client side.
Make sure to set the side in RetroMCP to client.


- create a regular [RetroMCP-Java](https://github.com/MCPHackers/RetroMCP-Java)
  v1.2 project using Minecraft version b1.7.3
- copy `client.patch`, `exceptions.exc`, and `mappings.tiny`
  into `conf/` (replace existing)
- decompile (client only)! now it's Yourcraft!


My idea to use Feather came from the [Authentic Adventure](https://github.com/BlueStaggo/AuthenticAdventure/)
mod for 1.2.5. `exceptions.exc` contains all of those exceptions,
including probably many that are unused here.

Modified [Feather](https://github.com/OrnitheMC/feather) mappings used
under the [CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/)
license.
