## Overview
There are only a few configuration options for MCTowns, but what options there are generally change a lot.

## Configuration File
The configuration file is located at `.../plugins/MCTowns/config.yml`.

## Configuration Options

<table>
  <tr>
    <td><b>Option Name</b></td>
    <td><b>Type</b></td>
    <td><b>Default Value</b></td>
    <td><b>Description</b></td>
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
    <td>Whether or not mayors can buy territories.</td>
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
    <td>(empty)</td>
    <td>Whether the plugin should run in debug mode. Don't enable this unless you're debugging.</td>
  </tr>
</table>