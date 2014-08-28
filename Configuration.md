## Overview

Server-wide configuration settings are done in `.../plugins/MCTowns/config.yml`

## Configuration File
The configuration file is located at `.../plugins/MCTowns/config.yml`.

The table below explains what the 'type' column means in the "Configuration Options" section.
<table>
  <tr>
    <td><b>Value Type</b></td>
    <td><b>Explanation</b></td>
    <td><b>Example</b></td>
  </tr>
  <tr>
    <td>integer</td>
    <td>An integer.</td>
    <td>7, 8, 9...</td>
  </tr>
  <tr>
    <td>float</td>
    <td>A single-precision floating-point number.</td>
    <td>2.43, 6.555, 1.34543...</td>
  </tr>
  <tr>
    <td>boolean</td>
    <td>Either 'true' or 'false'</td>
    <td>true, false</td>
  </tr>
  <tr>
    <td>(empty)</td>
    <td>In the config, the key exists but there is no value.</td>
    <td>defaultTown: </td>
  </tr>
  <tr>
    <td>(unlisted)</td>
    <td>Both the key and value are not listed in the default config.</td>
    <td></td>
  </tr>
</table>

## Configuration Options
<table>
  <tr>
    <td><b>Option Name</b></td>
    <td><b>Type</b></td>
    <td><b>Default Value</b></td>
    <td><b>Description</b></td>
  </tr>
  <tr>
    <td>defaultTown</td>
    <td>String</td>
    <td>(empty)</td>
    <td>If a town name is specified here, players joining the server for the first time will be added to this town.</td>
  </tr>
  <tr>
    <td>economyEnabled</td>
    <td>boolean</td>
    <td>false</td>
    <td>Whether or not economy features are enabled.</td>
  </tr>
  <tr>
    <td>mayorsCanBuyTerritories</td>
    <td>boolean</td>
    <td>false</td>
    <td>Whether or not mayors can create territories with `/town add territory` by paying money on a per-column basis (defined by pricePerXZBlock).</td>
  </tr>
  <tr>
    <td>pricePerXZBlock</td>
    <td>float</td>
    <td>0.0</td>
    <td>Amount a player will be charged for each column of blocks (from sky to bedrock) when purchasing a new territory.</td>
  </tr>
  <tr>
    <td>minNumPlayersToBuyTerritory</td>
    <td>integer</td>
    <td>3</td>
    <td>Minimum number of players that must be in a town before the town can buy territories.</td>
  </tr>
  <tr>
    <td>allowTownFriendlyFireManagement</td>
    <td>boolean</td>
    <td>false</td>
    <td>If enabled, mayors will be able to toggle whether players can damage fellow townmates in PvP.</td>
  </tr>
  <tr>
    <td>qsTool</td>
    <td>integer</td>
    <td>290</td>
    <td>Item ID of the quick-select tool.</td>
  </tr>
  <tr>
    <td>debugModeEnabled</td>
    <td>boolean</td>
    <td>(unlisted)</td>
    <td>Whether the plugin should run in debug mode. Don't enable this unless you're debugging.</td>
  </tr>
  <tr>
    <td>territoryXZSizeLimit</td>
    <td>integer</td>
    <td>800</td>
    <td>Maximum number of tiles in the XZ plane that a mayor can use when making a territory. MCT Admins bypass this limit.</td>
  </tr>
</table>

## Permissions

To set up permissions, see the [Permissions](https://github.com/jmhertlein/MCTowns/wiki/Permissons) page.