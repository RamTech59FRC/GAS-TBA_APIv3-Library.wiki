Below is a list of _Event Functions_ located in the **Event Functions.js** file. 

Click on a function heading and it shows the TBA Equivalent along with all the details.

<details>
 <summary>getEvents</summary>

```js
/**
 * Mirror of: /events/{year}
 * 
 * Gets a list of events in the given year.
 * 
 * @param {Number}
 *            year - Year, must be 4 digits
 * @param {String}
 *            header - optional header if requesting specific info - consult TBA
 *            API
 * @param {Boolean}
 *            raw - optional config for raw JSON output instead of preformatted
 *            array. Will not output to cells
 * @returns {Array} returns a list of events in the given year
 */
function getEvents(year, header, raw) {...}
```
</details>

<details>
 <summary>getEventsSimple</summary>

```js
/**
 * Mirror of: /events/{year}/simple
 * 
 * Gets a simple-list of events in the given year.
 * 
 * @param {Number}
 *            year - Year, must be 4 digits
 * @param {String}
 *            header - optional header if requesting specific info - consult TBA
 *            API
 * @param {Boolean}
 *            raw - optional config for raw JSON output instead of preformatted
 *            array. Will not output to cells
 * @returns {Array} returns a simple-list of events in the given year
 */
function getEventsSimple(year, header, raw) {...}
```
</details>

<details>
 <summary>getEventKeys</summary>

```js
/**
 * Mirror of: /events/{year}/keys
 * 
 * Gets a list of event keys in the given year.
 * 
 * @param {String}
 *            year - Year, must be 4 digits
 * @param {Boolean}
 *            raw - optional config for raw JSON output instead of preformatted
 *            array. Will not output to cells
 * @returns {Array} returns a list of event keys in the given year
 */
function getEventKeys(year, header, raw) {...}
```
</details>

<details>
 <summary>getEventTeams</summary>

```js
/**
 * Mirror of: /event/{event_key}/teams
 * 
 * Gets a list of teams that competed in the given event
 * 
 * @param {String}
 *            eventKey - FRC Event Key
 * @param {String}
 *            header - optional header if requesting specific info - consult TBA
 *            API
 * @param {Boolean}
 *            raw - optional config for raw JSON output instead of preformatted
 *            array. Will not output to cells
 * @returns {Array} returns a list of teams that competed in the given event
 */
function getEventTeams(eventKey, header, raw) {...}
```
</details>

<details>
 <summary>getEventTeamsSimple</summary>

```js
/**
 * Mirror of: /event/{event_key}/teams/simple
 * 
 * Gets a list of simple teams that competed in the given event
 * 
 * @param {String}
 *            eventKey - FRC Event Key
 * @param {String}
 *            header - optional header if requesting specific info - consult TBA
 *            API
 * @param {Boolean}
 *            raw - optional config for raw JSON output instead of preformatted
 *            array. Will not output to cells
 * @returns {Array} returns a list of simple teams that competed in the given
 *          event
 */
function getEventTeamsSimple(eventKey, header, raw) {...}
```
</details>

<details>
 <summary>getEventTeamKeys</summary>

```js
/**
 * Mirror of: /event/{event_key}/teams/keys
 * 
 * Gets a list of team keys that competed in the given event
 * 
 * @param {String}
 *            eventKey - FRC Event Key
 * @param {Boolean}
 *            raw - optional config for raw JSON output instead of preformatted
 *            array. Will not output to cells
 * @returns {Array} returns a list of team keys that competed in the given event
 */
function getEventTeamKeys(eventKey, raw) {...}
```
</details>

<details>
 <summary>getEventTeamStatuses</summary>

```js
/**
 * Mirror of: /event/{event_key}/teams/statuses
 * 
 * Gets a key-value list of the event statuses for teams competing at the given
 * event.
 * 
 * @param {String}
 *            eventKey - FRC Event Key
 * @param {String}
 *            header - optional header if requesting specific info - consult TBA
 *            API
 * @param {Boolean}
 *            raw - optional config for raw JSON output instead of preformatted
 *            array. Will not output to cells
 * @returns {Array} returns a key-value list of the event statuses for teams
 *          competing at the given event
 */
function getEventTeamStatuses(eventKey, header, raw) {...}
```
</details>

<details>
 <summary>getEvent</summary>

```js
/**
 * Mirror of: /event/{event_key}
 * 
 * Gets an event.
 * 
 * @param {String}
 *            eventKey - FRC Event Key
 * @param {String}
 *            header - optional header if requesting specific info - consult TBA
 *            API
 * @param {Boolean}
 *            raw - optional config for raw JSON output instead of preformatted
 *            array. Will not output to cells
 * @returns {Array} returns the event associated with the event key
 */
function getEvent(eventKey, header, raw) {...}
```
</details>

<details>
 <summary>getEventSimple</summary>

```js
/**
 * Mirror of: /event/{event_key}/simple
 * 
 * Gets a simple event.
 * 
 * @param {String}
 *            eventKey - FRC Event Key
 * @param {String}
 *            header - optional header if requesting specific info - consult TBA
 *            API
 * @param {Boolean}
 *            raw - optional config for raw JSON output instead of preformatted
 *            array. Will not output to cells
 * @returns {Array} returns the simple event associated with the event key
 */
function getEventSimple(eventKey, header, raw) {...}
```
</details>

<details>
 <summary>getOPRs</summary>

```js
/**
 * Mirror of: /event/{event_key}/oprs
 * 
 * Gets a set of Event OPRs (including OPR, DPR, and CCWM) for the given Event.
 * 
 * @param {String}
 *            eventKey - FRC Event Key
 * @param {String}
 *            header - optional header if requesting specific info - consult TBA
 *            API
 * @param {Boolean}
 *            raw - optional config for raw JSON output instead of preformatted
 *            array. Will not output to cells
 * @returns {Array} returns the Event OPRs (including OPR, DPR, and CCWM) for
 *          the given Event
 */
function getOPRs(eventKey, header, raw) {...}
```
</details>

<details>
 <summary>getPredictions</summary>

```js
/**
 * Mirror of: /event/{event_key}/predictions
 * 
 * Gets information on TBA-generated predictions for the given Event. Contains
 * year-specific information.
 * 
 * @param {String}
 *            eventKey - FRC Event Key
 * @param {String}
 *            header - optional header if requesting specific info - consult TBA
 *            API
 * @param {Boolean}
 *            raw - optional config for raw JSON output instead of preformatted
 *            array. Will not output to cells
 * @returns {Array} returns information on TBA-generated predictions for the
 *          given Event. Contains year-specific information
 */
function getPredictions(eventKey, header, raw) {...}
```
</details>

<details>
 <summary>getMatches</summary>

```js
/**
 * Mirror of: /event/{event_key}/matches
 * 
 * Gets a list of matches for the given event
 * 
 * @param {String}
 *            eventKey - FRC Event Key
 * @param {String}
 *            header - optional header if requesting specific info - consult TBA
 *            API
 * @param {Boolean}
 *            raw - optional config for raw JSON output instead of preformatted
 *            array. Will not output to cells
 * @returns {Array} returns a list of matches for the given event
 */

function getMatches(eventKey, header, raw) {...}
```
</details>

<details>
 <summary>getMatchesSimple</summary>

```js
/**
 * Mirror of: /event/{event_key}/matches/simple
 * 
 * Gets a simple list of matches for the given event
 * 
 * @param {String}
 *            eventKey - FRC Event Key
 * @param {String}
 *            header - optional header if requesting specific info - consult TBA
 *            API
 * @param {Boolean}
 *            raw - optional config for raw JSON output instead of preformatted
 *            array. Will not output to cells
 * @returns {Array} returns a simple list of matches for the given event
 */

function getMatchesSimple(eventKey, header, raw) {...}
```
</details>

<details>
 <summary>getMatchKeys</summary>

```js
/**
 * Mirror of: /event/{event_key}/matches/keys
 * 
 * Gets a list of match keys for the given event.
 * 
 * @param {String}
 *            eventKey - FRC Event Key
 * @param {Boolean}
 *            raw - optional config for raw JSON output instead of preformatted
 *            array. Will not output to cells
 * @returns {Array} returns a list of match keys for the given event
 */

function getMatchKeys(eventKey) {...}
```
</details>

<details>
 <summary>getEventAwards</summary>

```js
/**
 * Mirror of: /event/{event_key}/awards
 * 
 * Gets a list of awards from the given event.
 * 
 * @param {String}
 *            eventKey - FRC Event Key
 * @param {String}
 *            header - optional header if requesting specific info - consult TBA
 *            API
 * @param {Boolean}
 *            raw - optional config for raw JSON output instead of preformatted
 *            array. Will not output to cells
 * @returns {Array} returns a list of awards from the given event
 */

function getEventAwards(eventKey, header, raw) {...}
```
</details>

<details>
 <summary>getEventAlliances</summary>

```js
/**
 * Mirror of: /event/{event_key}/alliances
 * 
 * Gets a list of Elimination Alliances for the given Event.
 * 
 * @param {String}
 *            eventKey - FRC Event Key
 * @param {String}
 *            header - optional header if requesting specific info - consult TBA
 *            API
 * @param {Boolean}
 *            raw - optional config for raw JSON output instead of preformatted
 *            array. Will not output to cells
 * @returns {Array} returns a list of Elimination Alliances for the given Event
 */
function getEventAlliances(eventKey, header, raw) {...}
```
</details>

<details>
 <summary>getEventInsights</summary>

```js
/**
 * Mirror of: /event/{event_key}/insights
 * 
 * Gets a set of Event-specific insights for the given Event.
 * 
 * @param {String}
 *            eventKey - FRC Event Key
 * @param {String}
 *            header - optional header if requesting specific info - consult TBA
 *            API
 * @param {Boolean}
 *            raw - optional config for raw JSON output instead of preformatted
 *            array. Will not output to cells
 * @returns {Array} returns a set of Event-specific insights for the given Event
 */
function getEventInsights(eventKey, header, raw) {...}
```
</details>

<details>
 <summary>getEventRankings</summary>

```js
/**
 * Mirror of: /event/{event_key}/rankings
 * 
 * Gets a list of team rankings for the Event.
 * 
 * @param {String}
 *            eventKey - FRC Event Key
 * @param {String}
 *            header - optional header if requesting specific info - consult TBA
 *            API
 * @param {Boolean}
 *            raw - optional config for raw JSON output instead of preformatted
 *            array. Will not output to cells
 * @returns {Array} returns a list of team rankings for the Event
 */
function getEventRankings(eventKey, header, raw) {...}
```
</details>

<details>
 <summary>getEventDistrictPoints</summary>

```js
/**
 * Mirror of: /event/{event_key}/district_points
 * 
 * Gets a list of team rankings for a District Event.
 * 
 * @param {String}
 *            eventKey - FRC Event Key
 * @param {String}
 *            header - optional header if requesting specific info - consult TBA
 *            API
 * @param {Boolean}
 *            raw - optional config for raw JSON output instead of preformatted
 *            array. Will not output to cells
 * @returns {Array} returns a list of team rankings for a District Event
 */
function getEventDistrictPoints(eventKey, header, raw) {...}
```
</details>

<details>
 <summary>getEventTimeseries</summary>

```js
/**
 * Mirror of: /event/{event_key}/matches/timeseries
 * 
 * Gets an array of Match Keys for the given event key that have timeseries
 * data. Returns an empty array if no matches have timeseries data. WARNING:
 * This is not official data, and is subject to a significant possibility of
 * error, or missing data. Do not rely on this data for any purpose. In fact,
 * pretend we made it up. WARNING: This endpoint and corresponding data models
 * are under active development and may change at any time, including in
 * breaking ways.
 * 
 * @param {String}
 *            eventKey - FRC Event Key
 * @param {Boolean}
 *            raw - optional config for raw JSON output instead of preformatted
 *            array. Will not output to cells
 * @returns {Array} returns a list of team rankings for a District Event
 */
function getEventTimeseries(eventKey, raw) {...}
```
</details>
<br/>

[**Back to Home**](https://github.com/RamTech59FRC/GAS-TBA_APIv3-Library/wiki)