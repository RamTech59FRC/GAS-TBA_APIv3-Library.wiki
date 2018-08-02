Below is a list of _Team Functions_ located in the **Team Functions.js** file. 

Click on a function heading and it shows the TBA Equivalent along with all the details.

<details>
 <summary>getTeams</summary>

```js
/**
 * Mirror of: /teams/{page_num}
 * 
 * Returns an array of teams per page in groups of 500
 * 
 * @param {Number}
 *            pageNum - page num of results, zero indexed
 * @param {String}
 *            header - optional header if requesting specific info - consult TBA
 *            API
 * @param {Boolean}
 *            raw - optional config for raw JSON output instead of preformatted
 *            array. Will not output to cells
 * @returns {Array} returns an array of teams per page in groups of 500
 */
function getTeams(pageNum, header, raw) {...}
```
</details>

<details>
 <summary>getTeamsSimple</summary>

```js
/**
 * Mirror of: /teams/{page_num}/simple
 * 
 * Returns an array of teams_simple per page in groups of 500
 * 
 * @param {Number}
 *            pageNum - page num of results, zero indexed
 * @param {String}
 *            header - optional header if requesting specific info - consult TBA
 *            API
 * @param {Boolean}
 *            raw - optional config for raw JSON output instead of preformatted
 *            array. Will not output to cells
 * @returns {Array} returns an array of teams_simple per page in groups of 500
 */
function getTeamsSimple(pageNum, header, raw) {...}
```
</details>

<details>
 <summary>getTeamKeys</summary>

```js
/**
 * Mirror of: /teams/{page_num}/keys
 * 
 * Returns an array of team keys per page in groups of 500
 * 
 * @param {Number}
 *            pageNum - page num of results, zero indexed
 * @param {Boolean}
 *            raw - optional config for raw JSON output instead of preformatted
 *            array. Will not output to cells
 * @returns {Array} returns an array of team keys per page in groups of 500
 */
function getTeamKeys(pageNum, raw) {...}
```
</details>

<details>
 <summary>getTeamsYear</summary>

```js
/**
 * Mirror of: /teams/{year}/{page_num}
 * 
 * Returns an array of teams that competed in the specified year per page in
 * groups of 500
 * 
 * @param {Number}
 *            year - Year, must be 4 digits
 * @param {Number}
 *            pageNum - page num of results, zero indexed
 * @param {String}
 *            header - optional header if requesting specific info - consult TBA
 *            API
 * @param {Boolean}
 *            raw - optional config for raw JSON output instead of preformatted
 *            array. Will not output to cells
 * @returns {Array} returns an array of teams that competed in the specified
 *          year per page in groups of 500
 */
function getTeamsYear(year, pageNum, header, raw) {...}
```
</details>

<details>
 <summary>getTeamsYearSimple</summary>

```js
/**
 * Mirror of: /teams/{year}/{page_num}/simple
 * 
 * Returns an array of teams_simple that competed in the specified year per page
 * in groups of 500
 * 
 * @param {Number}
 *            year - Year, must be 4 digits
 * @param {Number}
 *            pageNum - page num of results, zero indexed
 * @param {String}
 *            header - optional header if requesting specific info - consult TBA
 *            API
 * @param {Boolean}
 *            raw - optional config for raw JSON output instead of preformatted
 *            array. Will not output to cells
 * @returns {Array} returns an array of teams_simple that competed in the
 *          specified year per page in groups of 500
 */
function getTeamsYearSimple(year, pageNum, header, raw) {...}
```
</details>

<details>
 <summary>getTeamKeysYear</summary>

```js
/**
 * Mirror of: /teams/{year}/{page_num}/keys
 * 
 * Returns an array of teams_simple that competed in the specified year per page
 * in groups of 500
 * 
 * @param {Number}
 *            year - Year, must be 4 digits
 * @param {Number}
 *            pageNum - page num of results, zero indexed
 * @param {String}
 *            header - optional header if requesting specific info - consult TBA
 *            API
 * @param {Boolean}
 *            raw - optional config for raw JSON output instead of preformatted
 *            array. Will not output to cells
 * @returns {Array} returns an array of teams_simple that competed in the
 *          specified year per page in groups of 500
 */
function getTeamKeysYear(year, pageNum, header, raw) {...}
```
</details>

<details>
 <summary>getTeam</summary>

```js
/**
 * Mirror of: /team/{team_key}
 * 
 * Gets the team information specified by the team key
 * 
 * @param {String}
 *            teamKey - FRC team key
 * @param {String}
 *            header - optional header if requesting specific info - consult TBA
 *            API
 * @param {Boolean}
 *            raw - optional config for raw JSON output instead of preformatted
 *            array. Will not output to cells
 * @returns {Array} returns the information pertaining to the team
 */
function getTeam(teamKey, header, raw) {...}
```
</details>

<details>
 <summary>getTeamSimple</summary>

```js
/**
 * Mirror of: /team/{team_key}/simple
 * 
 * Gets the simplified team information specified by the team key
 * 
 * @param {String}
 *            teamKey - FRC team key
 * @param {String}
 *            header - optional header if requesting specific info - consult TBA
 *            API
 * @param {Boolean}
 *            raw - optional config for raw JSON output instead of preformatted
 *            array. Will not output to cells
 * @returns {Array} returns the simplified information pertaining to the team
 */
function getTeamSimple(teamKey, header, raw) {...}
```
</details>

<details>
 <summary>getYearsParticipated</summary>

```js
/**
 * Mirror of: /team/{team_key}/years_participated
 * 
 * Gets the years that the specified team has participated
 * 
 * @param {String}
 *            teamKey - FRC team key
 * @param {Boolean}
 *            raw - optional config for raw JSON output instead of preformatted
 *            array. Will not output to cells
 * @returns {Array} returns the years that the team has participated
 */
function getYearsParticipated(teamKey, raw) {...}
```
</details>

<details>
 <summary>getTeamDistricts</summary>

```js
/**
 * Mirror of: /team/{team_key}/districts
 * 
 * Gets an array of districts representing each year the team was in a district.
 * Will return an empty array if the team was never in a district.
 * 
 * @param {String}
 *            teamKey - FRC team key
 * @param {String}
 *            header - optional header if requesting specific info - consult TBA
 *            API
 * @param {Boolean}
 *            raw - optional config for raw JSON output instead of preformatted
 *            array. Will not output to cells
 * @returns {Array} returns an array of districts representing each year the
 *          team was in a district
 */
function getTeamDistricts(teamKey, header, raw) {...}
```
</details>

<details>
 <summary>getRobots</summary>

```js
/**
 * Mirror of: /team/{team_key}/robots
 * 
 * Gets a list of year and robot name pairs for each year that a robot name was
 * provided. Will return an empty array if the team has never named a robot.
 * 
 * @param {String}
 *            teamKey - FRC team key
 * @param {String}
 *            header - optional header if requesting specific info - consult TBA
 *            API
 * @param {Boolean}
 *            raw - optional config for raw JSON output instead of preformatted
 *            array. Will not output to cells
 * @returns {Array} returns a list of year and robot name pairs for each year
 *          that a robot name was provided
 */
function getRobots(teamKey, header, raw) {...}
```
</details>

<details>
 <summary>getTeamEvents</summary>

```js
/**
 * Mirror of: /team/{team_key}/events
 * 
 * Gets a list of all events this team has competed at.
 * 
 * @param {String}
 *            teamKey - FRC team key
 * @param {String}
 *            header - optional header if requesting specific info - consult TBA
 *            API
 * @param {Boolean}
 *            raw - optional config for raw JSON output instead of preformatted
 *            array. Will not output to cells
 * @returns {Array} returns a list of all events this team has competed at
 */
function getTeamEvents(teamKey, header, raw) {...}
```
</details>

<details>
 <summary>getTeamEventsSimple</summary>

```js
/**
 * Mirror of: /team/{team_key}/events/simple
 * 
 * Gets a short-form list of all events this team has competed at.
 * 
 * @param {String}
 *            teamKey - FRC team key
 * @param {String}
 *            header - optional header if requesting specific info - consult TBA
 *            API
 * @param {Boolean}
 *            raw - optional config for raw JSON output instead of preformatted
 *            array. Will not output to cells
 * @returns {Array} returns a short-form list of all events this team has
 *          competed at
 */
function getTeamEventsSimple(teamKey, header, raw) {...}
```
</details>

<details>
 <summary>getTeamEventKeys</summary>

```js
/**
 * Mirror of: /team/{team_key}/events/keys
 * 
 * Gets a list of the event keys for all events this team has competed at.
 * 
 * @param {String}
 *            teamKey - FRC team key
 * @param {Boolean}
 *            raw - optional config for raw JSON output instead of preformatted
 *            array. Will not output to cells
 * @returns {Array} returns a list of the event keys for all events this team
 *          has competed at
 */
function getTeamEventKeys(teamKey, raw) {...}
```
</details>

<details>
 <summary>getTeamEventsYear</summary>

```js
/**
 * Mirror of: /team/{team_key}/events/{year}
 * 
 * Gets a list of events this team has competed at in the given year.
 * 
 * @param {String}
 *            teamKey - FRC team key
 * @param {Number}
 *            year - Year, must be 4 digits
 * @param {String}
 *            header - optional header if requesting specific info - consult TBA
 *            API
 * @param {Boolean}
 *            raw - optional config for raw JSON output instead of preformatted
 *            array. Will not output to cells
 * @returns {Array} returns a list of all events this team has competed at in
 *          the given year
 */
function getTeamEventsYear(teamKey, year, header, raw) {...}
```
</details>

<details>
 <summary>getTeamEventsYearSimple</summary>

```js
/**
 * Mirror of: /team/{team_key}/events/{year}/simple
 * 
 * Gets a short-form list of events this team has competed at in the given year.
 * 
 * @param {String}
 *            teamKey - FRC team key
 * @param {Number}
 *            year - Year, must be 4 digits
 * @param {String}
 *            header - optional header if requesting specific info - consult TBA
 *            API
 * @param {Boolean}
 *            raw - optional config for raw JSON output instead of preformatted
 *            array. Will not output to cells
 * @returns {Array} returns a short-form list of all events this team has
 *          competed at in the given year
 */
function getTeamEventsYearSimple(teamKey, year, header, raw) {...}
```
</details>

<details>
 <summary>getTeamEventYearKeys</summary>

```js
/**
 * Mirror of: /team/{team_key}/events/{year}/keys
 * 
 * Gets a list of the event keys for events this team has competed at in the
 * given year.
 * 
 * @param {String}
 *            teamKey - FRC team key
 * @param {Number}
 *            year - Year, must be 4 digits
 * @param {Boolean}
 *            raw - optional config for raw JSON output instead of preformatted
 *            array. Will not output to cells
 * @returns {Array} returns a list of the event keys for events this team has
 *          competed at in the given year
 */
function getTeamEventYearKeys(teamKey, year, raw) {...}
```
</details>

<details>
 <summary>getTeamEventsYearStatuses</summary>

```js
/**
 * Mirror of: /team/{team_key}/events/{year}/statuses
 * 
 * Gets a key-value list of the event statuses for events this team has competed
 * at in the given year.
 * 
 * @param {String}
 *            teamKey - FRC team key
 * @param {Number}
 *            year - Year, must be 4 digits
 * @param {String}
 *            header - optional header if requesting specific info - consult TBA
 *            API
 * @param {Boolean}
 *            raw - optional config for raw JSON output instead of preformatted
 *            array. Will not output to cells
 * @returns {Array} returns a key-value list of the event statuses for events
 *          this team has competed at in the given year
 */
function getTeamEventsYearStatuses(teamKey, year, header, raw) {...}
```
</details>

<details>
 <summary>getTeamEventMatches</summary>

```js
/**
 * Mirror of: /team/{team_key}/event/{event_key}/matches
 * 
 * Gets a list of matches for the given team and event.
 * 
 * @param {String}
 *            teamKey - FRC team key
 * @param {String}
 *            eventKey - FRC event key
 * @param {String}
 *            header - optional header if requesting specific info - consult TBA
 *            API
 * @param {Boolean}
 *            raw - optional config for raw JSON output instead of preformatted
 *            array. Will not output to cells
 * @returns {Array} returns a list of matches for the given team and event
 */
function getTeamEventMatches(teamKey, eventKey, header, raw) {...}
```
</details>

<details>
 <summary>getTeamEventMatchesSimple</summary>

```js
/**
 * Mirror of: /team/{team_key}/event/{event_key}/matches/simple
 * 
 * Gets a short-form list of matches for the given team and event.
 * 
 * @param {String}
 *            teamKey - FRC team key
 * @param {String}
 *            eventKey - FRC event key
 * @param {String}
 *            header - optional header if requesting specific info - consult TBA
 *            API
 * @param {Boolean}
 *            raw - optional config for raw JSON output instead of preformatted
 *            array. Will not output to cells
 * @returns {Array} returns a short-form list of matches for the given team and
 *          event
 */
function getTeamEventMatchesSimple(teamKey, eventKey, header, raw) {...}
```
</details>

<details>
 <summary>getTeamMatchKeys</summary>

```js
/**
 * Mirror of: /team/{team_key}/event/{event_key}/matches/keys
 * 
 * Gets a list of the match keys for specified event.
 * 
 * @param {String}
 *            teamKey - FRC team key
 * @param {String}
 *            eventKey - FRC event key
 * @param {Boolean}
 *            raw - optional config for raw JSON output instead of preformatted
 *            array. Will not output to cells
 * @returns {Array} returns a list of the match keys for specified event
 */
function getTeamMatchKeys(teamKey, eventKey, raw) {...}
```
</details>

<details>
 <summary>getTeamEventAwards</summary>

```js
/**
 * Mirror of: /team/{team_key}/event/{event_key}/awards
 * 
 * Gets a list of awards the given team won at the given event.
 * 
 * @param {String}
 *            teamKey - FRC team key
 * @param {String}
 *            eventKey - FRC event key
 * @param {String}
 *            header - optional header if requesting specific info - consult TBA
 *            API
 * @param {Boolean}
 *            raw - optional config for raw JSON output instead of preformatted
 *            array. Will not output to cells
 * @returns {Array} returns a list of awards the given team won at the given
 *          event
 */
function getTeamEventAwards(teamKey, eventKey, header, raw) {...}
```
</details>

<details>
 <summary>getTeamEventStatus</summary>

```js
/**
 * Mirror of: /team/{team_key}/event/{event_key}/status
 * 
 * Gets the competition rank and status of the team at the given event.
 * 
 * @param {String}
 *            teamKey - FRC team key
 * @param {String}
 *            eventKey - FRC event key
 * @param {String}
 *            header - optional header if requesting specific info - consult TBA
 *            API
 * @param {Boolean}
 *            raw - optional config for raw JSON output instead of preformatted
 *            array. Will not output to cells
 * @returns {Array} returns the competition rank and status of the team at the
 *          given event
 */
function getTeamEventStatus(teamKey, eventKey, header, raw) {...}
```
</details>

<details>
 <summary>getTeamAwards</summary>

```js
/**
 * Mirror of: /team/{team_key}/awards
 * 
 * Gets a list of awards the given team has won.
 * 
 * @param {String}
 *            teamKey - FRC team key
 * @param {String}
 *            header - optional header if requesting specific info - consult TBA
 *            API
 * @param {Boolean}
 *            raw - optional config for raw JSON output instead of preformatted
 *            array. Will not output to cells
 * @returns {Array} returns all the awards this team has won
 */
function getTeamAwards(teamKey, header, raw) {...}
```
</details>

<details>
 <summary>getTeamAwardsYear</summary>

```js
/**
 * Mirror of: /team/{team_key}/awards/{year}
 * 
 * Gets a list of awards the given team has won.
 * 
 * @param {String}
 *            teamKey - FRC team key
 * @param {Number}
 *            year - Year, must be 4 digits
 * @param {String}
 *            header - optional header if requesting specific info - consult TBA
 *            API
 * @param {Boolean}
 *            raw - optional config for raw JSON output instead of preformatted
 *            array. Will not output to cells
 * @returns {Array} returns all the awards this team has won
 */
function getTeamAwardsYear(teamKey, year, header, raw) {...}
```
</details>

<details>
 <summary>getTeamMatches</summary>

```js
/**
 * Mirror of: /team/{team_key}/matches/{year}
 * 
 * Gets a list of matches for the given team and year.
 * 
 * @param {String}
 *            teamKey - FRC team key
 * @param {Number}
 *            year - Year, must be 4 digits
 * @param {String}
 *            header - optional header if requesting specific info - consult TBA
 *            API
 * @param {Boolean}
 *            raw - optional config for raw JSON output instead of preformatted
 *            array. Will not output to cells
 * @returns {Array} returns all the matches the specified team was in for the
 *          specified year
 */
function getTeamMatches(teamKey, year, header, raw) {...}
```
</details>

<details>
 <summary>getTeamMatchesSimple</summary>

```js
/**
 * Mirror of: /team/{team_key}/matches/{year}/simple
 * 
 * Gets a list of matches for the given team and year.
 * 
 * @param {String}
 *            teamKey - FRC team key
 * @param {Number}
 *            year - Year, must be 4 digits
 * @param {String}
 *            header - optional header if requesting specific info - consult TBA
 *            API
 * @param {Boolean}
 *            raw - optional config for raw JSON output instead of preformatted
 *            array. Will not output to cells
 * @returns {Array} returns all the matches the specified team was in for the
 *          specified year simplified
 */
function getTeamMatchesSimple(teamKey, year, header, raw) {...}
```
</details>

<details>
 <summary>getTeamMatchKeysYear</summary>

```js
/**
 * Mirror of: /team/{team_key}/matches/{year}/keys
 * 
 * Gets a list of match keys for matches for the given team and year.
 * 
 * @param {String}
 *            teamKey - FRC team key
 * @param {Number}
 *            year - Year, must be 4 digits
 * @param {Boolean}
 *            raw - optional config for raw JSON output instead of preformatted
 *            array. Will not output to cells
 * @returns {Array} returns all match string keys for each match
 */
function getTeamMatchKeysYear(teamKey, year, raw) {...}
```
</details>

<details>
 <summary>getTeamMedia</summary>

```js
/**
 * Mirror of: /team/{team_key}/media/{year}
 * 
 * Gets a list of match keys for matches for the given team and year.
 * 
 * @param {String}
 *            teamKey - FRC team key
 * @param {Number}
 *            year - Year, must be 4 digits
 * @param {String}
 *            header - optional header if requesting specific info - consult TBA
 *            API
 * @param {Boolean}
 *            raw - optional config for raw JSON output instead of preformatted
 *            array. Will not output to cells
 * @returns {Array} returns all the media associated with this team for the
 *          specified year
 */
function getTeamMedia(teamKey, year, header, raw) {...}
```
</details>

<details>
 <summary>getTeamMediaTag</summary>

```js
/**
 * Mirror of: /team/{team_key}/media/tag/{media_tag}
 * 
 * Gets a list of match keys for matches for the given team and tag.
 * 
 * @param {String}
 *            teamKey - FRC team key
 * @param {String}
 *            mediaTag - Media tag
 * @param {String}
 *            header - optional header if requesting specific info - consult TBA
 *            API
 * @param {Boolean}
 *            raw - optional config for raw JSON output instead of preformatted
 *            array. Will not output to cells
 * @returns {Array} returns a list of Media (videos / pictures) for the given
 *          team and tag.
 */
function getTeamMediaTag(teamKey, mediaTag, header, raw) {...}
```
</details>

<details>
 <summary>getTeamMediaTagYear</summary>

```js
/**
 * Mirror of: /team/{team_key}/media/tag/{media_tag}/{year}
 * 
 * Gets a list of match keys for matches for the given team and year.
 * 
 * @param {String}
 *            teamKey - FRC team key
 * @param {String}
 *            mediaTag - Media tag
 * @param {Number}
 *            year - Year, must be 4 digits
 * @param {String}
 *            header - optional header if requesting specific info - consult TBA
 *            API
 * @param {Boolean}
 *            raw - optional config for raw JSON output instead of preformatted
 *            array. Will not output to cells
 * @returns {Array} returns all the media associated with this team for the
 *          specified year
 */
function getTeamMediaTagYear(teamKey, mediaTag, year, header, raw) {...}
```
</details>

<details>
 <summary>getTeamSocialMedia</summary>

```js
/**
 * Mirror of: /team/{team_key}/social_media
 * 
 * Gets a list of match keys for matches for the given team and year.
 * 
 * @param {String}
 *            teamKey - FRC team key
 * @param {String}
 *            header - optional header if requesting specific info - consult TBA
 *            API
 * @param {Boolean}
 *            raw - optional config for raw JSON output instead of preformatted
 *            array. Will not output to cells
 * @returns {Array} returns all social media associated with this team
 */
function getTeamSocialMedia(teamKey, header, raw) {...}
```
</details>
<br/>

[**Back to Home**](https://github.com/RamTech59FRC/GAS-TBA_APIv3-Library/wiki)