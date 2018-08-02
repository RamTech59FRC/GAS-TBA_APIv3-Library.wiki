Below is a list of _District Functions_ located in the **District Functions.js** file. 

Click on a function heading and it shows the TBA Equivalent along with all the details.

<details>
 <summary>getDistrictTeams</summary>

```js
/** 
 * Mirror of: /district/{district_key}/teams
 * 
 * Gets a list of teams that competed in events in the given district.
 * 
 * @param {String}
 *            districtKey - FRC District Key
 * @param {String}
 *            header - optional header if requesting specific info - consult TBA
 *            API
 * @param {Boolean}
 *            raw - optional config for raw JSON output instead of preformatted
 *            array. Will not output to cells
 * @returns {Array} returns a list of teams that competed in events in the given
 *          district
 */
function getDistrictTeams(districtKey, header, raw){...}
```
</details>

<details>
 <summary>getDistrictTeamsSimple</summary>

```js
/**
 * Mirror of: /district/{district_key}/teams/simple
 * 
 * Gets a simple list of teams that competed in events in the given district.
 * 
 * @param {String}
 *            districtKey - FRC District Key
 * @param {String}
 *            header - optional header if requesting specific info - consult TBA
 *            API
 * @param {Boolean}
 *            raw - optional config for raw JSON output instead of preformatted
 *            array. Will not output to cells
 * @returns {Array} returns a simple list of teams that competed in events in
 *          the given district
 */
function getDistrictTeamsSimple(districtKey, header, raw) {...}
```
</details>

<details>
 <summary>getDistrictTeamKeys</summary>

```js
/**
 * Mirror of: /district/{district_key}/teams/keys
 * 
 * Gets a list of team's keys that competed in events in the given district.
 * 
 * @param {String}
 *            districtKey - FRC District Key
 * @param {Boolean}
 *            raw - optional config for raw JSON output instead of preformatted
 *            array. Will not output to cells
 * @returns {Array} returns a list of team's keys that competed in events in the
 *          given district
 */
function getDistrictTeamKeys(districtKey, raw) {...}
```
</details>

<details>
 <summary>getDistrictEvents</summary>

```js
/**
 * Mirror of: /district/{district_key}/events
 * 
 * Gets a list of events in the given district.
 * 
 * @param {String}
 *            districtKey - FRC District Key
 * @param {String}
 *            header - optional header if requesting specific info - consult TBA
 *            API
 * @param {Boolean}
 *            raw - optional config for raw JSON output instead of preformatted
 *            array. Will not output to cells
 * @returns {Array} returns a list of events in the given district
 */
function getDistrictEvents(districtKey, header, raw) {...}
```
</details>

<details>
 <summary>getDistrictEventsSimple</summary>

```js
/**
 * Mirror of: /district/{district_key}/events/simple
 * 
 * Gets a simple list of events in the given district.
 * 
 * @param {String}
 *            districtKey - FRC District Key
 * @param {String}
 *            header - optional header if requesting specific info - consult TBA
 *            API
 * @param {Boolean}
 *            raw - optional config for raw JSON output instead of preformatted
 *            array. Will not output to cells
 * @returns {Array} returns a simple list of events in the given district
 */
function getDistrictEventsSimple(districtKey, header, raw) {...}
```
</details>

<details>
 <summary>getDistrictEventKeys</summary>

```js
/**
 * Mirror of: /district/{district_key}/events/keys
 * 
 * Gets a list of event keys for events in the given district.
 * 
 * @param {String}
 *            districtKey - FRC District Key
 * @param {Boolean}
 *            raw - optional config for raw JSON output instead of preformatted
 *            array. Will not output to cells
 * @returns {Array} returns a list of event keys for events in the given
 *          district
 */
function getDistrictEventKeys(districtKey, raw) {...}
```
</details>

<details>
 <summary>getDistricts</summary>

```js
/**
 * Mirror of: /districts/{year}
 * 
 * Gets a list of districts and their corresponding district key, for the given
 * year.
 * 
 * @param {Number}
 *            year - Year, must be 4 digits
 * @param {String}
 *            header - optional header if requesting specific info - consult TBA
 *            API
 * @param {Boolean}
 *            raw - optional config for raw JSON output instead of preformatted
 *            array. Will not output to cells
 * @returns {Array} returns a list of districts and their corresponding district
 *          key, for the given year.
 */
function getDistricts(year, header, raw) {...}
```
</details>

<details>
 <summary>getDistrictRankings</summary>

```js
/**
 * Mirror of: /district/{district_key}/rankings
 * 
 * Gets a list of team district rankings for the given district.
 * 
 * @param {String}
 *            districtKey - FRC District Key
 * @param {String}
 *            header - optional header if requesting specific info - consult TBA
 *            API
 * @param {Boolean}
 *            raw - optional config for raw JSON output instead of preformatted
 *            array. Will not output to cells
 * @returns {Array} returns a list of team district rankings for the given
 *          district
 */
function getDistrictRankings(districtKey, header, raw) {...}
```
</details>
<br/>

[**Back to Home**](https://github.com/RamTech59FRC/GAS-TBA_APIv3-Library/wiki)