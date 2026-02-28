# League

## schedule
**URL Template**
`https://api-web.nhle.com/v1/schedule/{date}`

**Documented Path Parameters**
| Name | Regex                      |
|:-----|:---------------------------|
| date | [0-9]{4}-[0-9]{2}-[0-9]{2} |

**Documented Query Parameters**
| Name | Type |
|:-----|:-----|

---

## schedule_now
**URL Template**
`https://api-web.nhle.com/v1/schedule/now`

**Documented Path Parameters**
| Name | Regex |
|:-----|:------|

**Documented Query Parameters**
| Name | Type |
|:-----|:-----|

---

## schedule_calendar
**URL Template**
`https://api-web.nhle.com/v1/schedule-calendar/{date}`

**Documented Path Parameters**
| Name | Regex                      |
|:-----|:---------------------------|
| date | [0-9]{4}-[0-9]{2}-[0-9]{2} |

**Documented Query Parameters**
| Name | Type |
|:-----|:-----|

---

## schedule_calendar_now
**URL Template**
`https://api-web.nhle.com/v1/schedule-calendar/now`

**Documented Path Parameters**
| Name | Regex |
|:-----|:------|

**Documented Query Parameters**
| Name | Type |
|:-----|:-----|

---

## season
**URL Template**
`https://api-web.nhle.com/v1/season`

**Documented Path Parameters**
| Name | Regex |
|:-----|:------|

**Documented Query Parameters**
| Name | Type |
|:-----|:-----|

---

## standings
**URL Template**
`https://api-web.nhle.com/v1/standings/{date}`

**Documented Path Parameters**
| Name | Regex                      |
|:-----|:---------------------------|
| date | [0-9]{4}-[0-9]{2}-[0-9]{2} |

**Documented Query Parameters**
| Name | Type |
|:-----|:-----|

---

## standings_now
**URL Template**
`https://api-web.nhle.com/v1/standings/now`

**Documented Path Parameters**
| Name | Regex |
|:-----|:------|

**Documented Query Parameters**
| Name | Type |
|:-----|:-----|

---

## standings_season
**URL Template**
`https://api-web.nhle.com/v1/standings-season`

**Documented Path Parameters**
| Name | Regex |
|:-----|:------|

**Documented Query Parameters**
| Name | Type |
|:-----|:-----|

---

# Team

## club_schedule_month
**URL Template**
`https://api-web.nhle.com/v1/club-schedule/{team}/month/{month}`

**Documented Path Parameters**
| Name  | Regex             |
|:------|:------------------|
| team  | \w{3}             |
| month | [0-9]{4}-[0-9]{2} |

**Documented Query Parameters**
| Name | Type |
|:-----|:-----|

---

## club_schedule_month_now
**URL Template**
`https://api-web.nhle.com/v1/club-schedule/{team}/month/now`

**Documented Path Parameters**
| Name | Regex |
|:-----|:------|
| team | \w{3} |

**Documented Query Parameters**
| Name | Type |
|:-----|:-----|

---

## club_schedule_season
**URL Template**
`https://api-web.nhle.com/v1/club-schedule-season/{team}/{season}`

**Documented Path Parameters**
| Name   | Regex    |
|:-------|:---------|
| team   | \w{3}    |
| season | [0-9]{8} |

**Documented Query Parameters**
| Name | Type |
|:-----|:-----|

---

## club_schedule_season_now
**URL Template**
`https://api-web.nhle.com/v1/club-schedule-season/{team}/now`

**Documented Path Parameters**
| Name | Regex |
|:-----|:------|
| team | \w{3} |

**Documented Query Parameters**
| Name | Type |
|:-----|:-----|

---

## club_schedule_week
**URL Template**
`https://api-web.nhle.com/v1/club-schedule/{team}/week/{date}`

**Documented Path Parameters**
| Name | Regex                      |
|:-----|:---------------------------|
| team | \w{3}                      |
| date | [0-9]{4}-[0-9]{2}-[0-9]{2} |

**Documented Query Parameters**
| Name | Type |
|:-----|:-----|

---

## club_schedule_week_now
**URL Template**
`https://api-web.nhle.com/v1/club-schedule/{team}/week/now`

**Documented Path Parameters**
| Name | Regex |
|:-----|:------|
| team | \w{3} |

**Documented Query Parameters**
| Name | Type |
|:-----|:-----|

---

## club_stats
**URL Template**
`https://api-web.nhle.com/v1/club-stats/{team}/{season}/{gameType}`

**Documented Path Parameters**
| Name     | Regex      |
|:---------|:-----------|
| team     | \w{3}      |
| season   | [0-9]{8}   |
| gameType | [0-9]{1,2} |

**Documented Query Parameters**
| Name | Type |
|:-----|:-----|

---

## club_stats_now
**URL Template**
`https://api-web.nhle.com/v1/club-stats/{team}/now`

**Documented Path Parameters**
| Name | Regex |
|:-----|:------|
| team | \w{3} |

**Documented Query Parameters**
| Name | Type |
|:-----|:-----|

---

## club_stats_season
**URL Template**
`https://api-web.nhle.com/v1/club-stats-season/{team}`

**Documented Path Parameters**
| Name | Regex |
|:-----|:------|
| team | \w{3} |

**Documented Query Parameters**
| Name | Type |
|:-----|:-----|

---

## edge_team_detail
**URL Template**
`https://api-web.nhle.com/v1/edge/team-detail/{teamId}/{season}/{gameType}`

**Documented Path Parameters**
| Name     | Regex      |
|:---------|:-----------|
| teamId   | NA         |
| season   | [0-9]{8}   |
| gameType | [0-9]{1,2} |

**Documented Query Parameters**
| Name | Type |
|:-----|:-----|

---

## edge_team_detail_now
**URL Template**
`https://api-web.nhle.com/v1/edge/team-detail/{teamId}/now`

**Documented Path Parameters**
| Name   | Regex |
|:-------|:------|
| teamId | NA    |

**Documented Query Parameters**
| Name | Type |
|:-----|:-----|

---

## edge_team_landing
**URL Template**
`https://api-web.nhle.com/v1/edge/team-landing/{season}/{gameType}`

**Documented Path Parameters**
| Name     | Regex      |
|:---------|:-----------|
| season   | [0-9]{8}   |
| gameType | [0-9]{1,2} |

**Documented Query Parameters**
| Name | Type |
|:-----|:-----|

---

## edge_team_landing_now
**URL Template**
`https://api-web.nhle.com/v1/edge/team-landing/now`

**Documented Path Parameters**
| Name | Regex |
|:-----|:------|

**Documented Query Parameters**
| Name | Type |
|:-----|:-----|

---

## edge_team_shot_location_detail
**URL Template**
`https://api-web.nhle.com/v1/edge/team-shot-location-detail/{teamId}/{season}/{gameType}`

**Documented Path Parameters**
| Name     | Regex      |
|:---------|:-----------|
| teamId   | NA         |
| season   | [0-9]{8}   |
| gameType | [0-9]{1,2} |

**Documented Query Parameters**
| Name | Type |
|:-----|:-----|

---

## edge_team_shot_location_detail_now
**URL Template**
`https://api-web.nhle.com/v1/edge/team-shot-location-detail/{teamId}/now`

**Documented Path Parameters**
| Name   | Regex |
|:-------|:------|
| teamId | NA    |

**Documented Query Parameters**
| Name | Type |
|:-----|:-----|

---

## edge_team_shot_location_top_10
**URL Template**
`https://api-web.nhle.com/v1/edge/team-shot-location-top-10/{position}/{category}/{sortBy}/{season}/{gameType}`

**Documented Path Parameters**
| Name     | Regex      |
|:---------|:-----------|
| position | NA         |
| category | NA         |
| sortBy   | NA         |
| season   | [0-9]{8}   |
| gameType | [0-9]{1,2} |

**Documented Query Parameters**
| Name | Type |
|:-----|:-----|

---

## edge_team_shot_location_top_10_now
**URL Template**
`https://api-web.nhle.com/v1/edge/team-shot-location-top-10/{position}/{category}/{sortBy}/now`

**Documented Path Parameters**
| Name     | Regex |
|:---------|:------|
| position | NA    |
| category | NA    |
| sortBy   | NA    |

**Documented Query Parameters**
| Name | Type |
|:-----|:-----|

---

## edge_team_shot_speed_detail
**URL Template**
`https://api-web.nhle.com/v1/edge/team-shot-speed-detail/{teamId}/{season}/{gameType}`

**Documented Path Parameters**
| Name     | Regex      |
|:---------|:-----------|
| teamId   | NA         |
| season   | [0-9]{8}   |
| gameType | [0-9]{1,2} |

**Documented Query Parameters**
| Name | Type |
|:-----|:-----|

---

## edge_team_shot_speed_detail_now
**URL Template**
`https://api-web.nhle.com/v1/edge/team-shot-speed-detail/{teamId}/now`

**Documented Path Parameters**
| Name   | Regex |
|:-------|:------|
| teamId | NA    |

**Documented Query Parameters**
| Name | Type |
|:-----|:-----|

---

## edge_team_skating_distance_detail
**URL Template**
`https://api-web.nhle.com/v1/edge/team-skating-distance-detail/{teamId}/{season}/{gameType}`

**Documented Path Parameters**
| Name     | Regex      |
|:---------|:-----------|
| teamId   | NA         |
| season   | [0-9]{8}   |
| gameType | [0-9]{1,2} |

**Documented Query Parameters**
| Name | Type |
|:-----|:-----|

---

## edge_team_skating_distance_detail_now
**URL Template**
`https://api-web.nhle.com/v1/edge/team-skating-distance-detail/{teamId}/now`

**Documented Path Parameters**
| Name   | Regex |
|:-------|:------|
| teamId | NA    |

**Documented Query Parameters**
| Name | Type |
|:-----|:-----|

---

## edge_team_skating_distance_top_10
**URL Template**
`https://api-web.nhle.com/v1/edge/team-skating-distance-top-10/{positions}/{strength}/{sortBy}/{season}/{gameType}`

**Documented Path Parameters**
| Name      | Regex      |
|:----------|:-----------|
| positions | NA         |
| strength  | NA         |
| sortBy    | NA         |
| season    | [0-9]{8}   |
| gameType  | [0-9]{1,2} |

**Documented Query Parameters**
| Name | Type |
|:-----|:-----|

---

## edge_team_skating_distance_top_10_now
**URL Template**
`https://api-web.nhle.com/v1/edge/team-skating-distance-top-10/{positions}/{strength}/{sortBy}/now`

**Documented Path Parameters**
| Name      | Regex |
|:----------|:------|
| positions | NA    |
| strength  | NA    |
| sortBy    | NA    |

**Documented Query Parameters**
| Name | Type |
|:-----|:-----|

---

## edge_team_skating_speed_detail
**URL Template**
`https://api-web.nhle.com/v1/edge/team-skating-speed-detail/{teamId}/{season}/{gameType}`

**Documented Path Parameters**
| Name     | Regex      |
|:---------|:-----------|
| teamId   | NA         |
| season   | [0-9]{8}   |
| gameType | [0-9]{1,2} |

**Documented Query Parameters**
| Name | Type |
|:-----|:-----|

---

## edge_team_skating_speed_detail_now
**URL Template**
`https://api-web.nhle.com/v1/edge/team-skating-speed-detail/{teamId}/now`

**Documented Path Parameters**
| Name   | Regex |
|:-------|:------|
| teamId | NA    |

**Documented Query Parameters**
| Name | Type |
|:-----|:-----|

---

## edge_team_skating_speed_top_10
**URL Template**
`https://api-web.nhle.com/v1/edge/team-skating-speed-top-10/{positions}/{sortBy}/{season}/{gameType}`

**Documented Path Parameters**
| Name      | Regex      |
|:----------|:-----------|
| positions | NA         |
| sortBy    | NA         |
| season    | [0-9]{8}   |
| gameType  | [0-9]{1,2} |

**Documented Query Parameters**
| Name | Type |
|:-----|:-----|

---

## edge_team_skating_speed_top_10_now
**URL Template**
`https://api-web.nhle.com/v1/edge/team-skating-speed-top-10/{positions}/{sortBy}/now`

**Documented Path Parameters**
| Name      | Regex |
|:----------|:------|
| positions | NA    |
| sortBy    | NA    |

**Documented Query Parameters**
| Name | Type |
|:-----|:-----|

---

## edge_team_zone_time_details
**URL Template**
`https://api-web.nhle.com/v1/edge/team-zone-time-details/{teamId}/{season}/{gameType}`

**Documented Path Parameters**
| Name     | Regex      |
|:---------|:-----------|
| teamId   | NA         |
| season   | [0-9]{8}   |
| gameType | [0-9]{1,2} |

**Documented Query Parameters**
| Name | Type |
|:-----|:-----|

---

## edge_team_zone_time_details_now
**URL Template**
`https://api-web.nhle.com/v1/edge/team-zone-time-details/{teamId}/now`

**Documented Path Parameters**
| Name   | Regex |
|:-------|:------|
| teamId | NA    |

**Documented Query Parameters**
| Name | Type |
|:-----|:-----|

---

## edge_team_zone_time_top_10
**URL Template**
`https://api-web.nhle.com/v1/edge/team-zone-time-top-10/{strength}/{sortBy}/{season}/{gameType}`

**Documented Path Parameters**
| Name     | Regex      |
|:---------|:-----------|
| strength | NA         |
| sortBy   | NA         |
| season   | [0-9]{8}   |
| gameType | [0-9]{1,2} |

**Documented Query Parameters**
| Name | Type |
|:-----|:-----|

---

## edge_team_zone_time_top_10_now
**URL Template**
`https://api-web.nhle.com/v1/edge/team-zone-time-top-10/{strength}/{sortBy}/now`

**Documented Path Parameters**
| Name     | Regex |
|:---------|:------|
| strength | NA    |
| sortBy   | NA    |

**Documented Query Parameters**
| Name | Type |
|:-----|:-----|

---

## roster
**URL Template**
`https://api-web.nhle.com/v1/roster/{team}/{season}`

**Documented Path Parameters**
| Name   | Regex    |
|:-------|:---------|
| team   | \w{3}    |
| season | [0-9]{8} |

**Documented Query Parameters**
| Name | Type |
|:-----|:-----|

---

## roster_current
**URL Template**
`https://api-web.nhle.com/v1/roster/{team}/current`

**Documented Path Parameters**
| Name | Regex |
|:-----|:------|
| team | \w{3} |

**Documented Query Parameters**
| Name | Type |
|:-----|:-----|

---

## roster_season
**URL Template**
`https://api-web.nhle.com/v1/roster-season/{team}`

**Documented Path Parameters**
| Name | Regex |
|:-----|:------|
| team | \w{3} |

**Documented Query Parameters**
| Name | Type |
|:-----|:-----|

---

## prospects
**URL Template**
`https://api-web.nhle.com/v1/prospects/{team}`

**Documented Path Parameters**
| Name | Regex |
|:-----|:------|
| team | \w{3} |

**Documented Query Parameters**
| Name | Type |
|:-----|:-----|

---

## scoreboard_team_now
**URL Template**
`https://api-web.nhle.com/v1/scoreboard/{team}/now`

**Documented Path Parameters**
| Name | Regex |
|:-----|:------|
| team | \w{3} |

**Documented Query Parameters**
| Name | Type |
|:-----|:-----|

---

# Player

## player_game_log
**URL Template**
`https://api-web.nhle.com/v1/player/{playerId}/game-log/{season}/{gameType}`

**Documented Path Parameters**
| Name     | Regex      |
|:---------|:-----------|
| playerId | NA         |
| season   | [0-9]{8}   |
| gameType | [0-9]{1,2} |

**Documented Query Parameters**
| Name | Type |
|:-----|:-----|

---

## player_game_log_now
**URL Template**
`https://api-web.nhle.com/v1/player/{playerId}/game-log/now`

**Documented Path Parameters**
| Name     | Regex |
|:---------|:------|
| playerId | NA    |

**Documented Query Parameters**
| Name | Type |
|:-----|:-----|

---

## player_landing
**URL Template**
`https://api-web.nhle.com/v1/player/{playerId}/landing`

**Documented Path Parameters**
| Name     | Regex |
|:---------|:------|
| playerId | NA    |

**Documented Query Parameters**
| Name | Type |
|:-----|:-----|

---

## player_spotlight
**URL Template**
`https://api-web.nhle.com/v1/player-spotlight`

**Documented Path Parameters**
| Name | Regex |
|:-----|:------|

**Documented Query Parameters**
| Name | Type |
|:-----|:-----|

---

# Skater

## cat_edge_skater_detail
**URL Template**
`https://api-web.nhle.com/v1/cat/edge/skater-detail/{playerId}/{season}/{gameType}`

**Documented Path Parameters**
| Name     | Regex      |
|:---------|:-----------|
| playerId | NA         |
| season   | [0-9]{8}   |
| gameType | [0-9]{1,2} |

**Documented Query Parameters**
| Name | Type |
|:-----|:-----|

---

## cat_edge_skater_detail_now
**URL Template**
`https://api-web.nhle.com/v1/cat/edge/skater-detail/{playerId}/now`

**Documented Path Parameters**
| Name     | Regex |
|:---------|:------|
| playerId | NA    |

**Documented Query Parameters**
| Name | Type |
|:-----|:-----|

---

## edge_skater_comparison
**URL Template**
`https://api-web.nhle.com/v1/edge/skater-comparison/{playerId}/{season}/{gameType}`

**Documented Path Parameters**
| Name     | Regex |
|:---------|:------|
| playerId | NA    |
| season   | NA    |
| gameType | NA    |

**Documented Query Parameters**
| Name | Type |
|:-----|:-----|

---

## edge_skater_comparison_now
**URL Template**
`https://api-web.nhle.com/v1/edge/skater-comparison/{playerId}/now`

**Documented Path Parameters**
| Name     | Regex |
|:---------|:------|
| playerId | NA    |

**Documented Query Parameters**
| Name | Type |
|:-----|:-----|

---

## edge_skater_detail
**URL Template**
`https://api-web.nhle.com/v1/edge/skater-detail/{playerId}/{season}/{gameType}`

**Documented Path Parameters**
| Name     | Regex      |
|:---------|:-----------|
| playerId | NA         |
| season   | [0-9]{8}   |
| gameType | [0-9]{1,2} |

**Documented Query Parameters**
| Name | Type |
|:-----|:-----|

---

## edge_skater_detail_now
**URL Template**
`https://api-web.nhle.com/v1/edge/skater-detail/{playerId}/now`

**Documented Path Parameters**
| Name     | Regex |
|:---------|:------|
| playerId | NA    |

**Documented Query Parameters**
| Name | Type |
|:-----|:-----|

---

## edge_skater_distance_top_10
**URL Template**
`https://api-web.nhle.com/v1/edge/skater-distance-top-10/{positions}/{strength}/{sortBy}/{season}/{gameType}`

**Documented Path Parameters**
| Name      | Regex      |
|:----------|:-----------|
| positions | NA         |
| strength  | NA         |
| sortBy    | NA         |
| season    | [0-9]{8}   |
| gameType  | [0-9]{1,2} |

**Documented Query Parameters**
| Name | Type |
|:-----|:-----|

---

## edge_skater_distance_top_10_now
**URL Template**
`https://api-web.nhle.com/v1/edge/skater-distance-top-10/{positions}/{strength}/{sortBy}/now`

**Documented Path Parameters**
| Name      | Regex |
|:----------|:------|
| positions | NA    |
| strength  | NA    |
| sortBy    | NA    |

**Documented Query Parameters**
| Name | Type |
|:-----|:-----|

---

## edge_skater_landing
**URL Template**
`https://api-web.nhle.com/v1/edge/skater-landing/{season}/{gameType}`

**Documented Path Parameters**
| Name     | Regex |
|:---------|:------|
| season   | NA    |
| gameType | NA    |

**Documented Query Parameters**
| Name | Type |
|:-----|:-----|

---

## edge_skater_landing_now
**URL Template**
`https://api-web.nhle.com/v1/edge/skater-landing/now`

**Documented Path Parameters**
| Name | Regex |
|:-----|:------|

**Documented Query Parameters**
| Name | Type |
|:-----|:-----|

---

## edge_skater_shot_location_detail
**URL Template**
`https://api-web.nhle.com/v1/edge/skater-shot-location-detail/{playerId}/{season}/{gameType}`

**Documented Path Parameters**
| Name     | Regex      |
|:---------|:-----------|
| playerId | NA         |
| season   | [0-9]{8}   |
| gameType | [0-9]{1,2} |

**Documented Query Parameters**
| Name | Type |
|:-----|:-----|

---

## edge_skater_shot_location_detail_now
**URL Template**
`https://api-web.nhle.com/v1/edge/skater-shot-location-detail/{playerId}/now`

**Documented Path Parameters**
| Name     | Regex |
|:---------|:------|
| playerId | NA    |

**Documented Query Parameters**
| Name | Type |
|:-----|:-----|

---

## edge_skater_shot_location_top_10
**URL Template**
`https://api-web.nhle.com/v1/edge/skater-shot-location-top-10/{position}/{category}/{sortBy}/{season}/{gameType}`

**Documented Path Parameters**
| Name     | Regex      |
|:---------|:-----------|
| position | NA         |
| category | NA         |
| sortBy   | NA         |
| season   | [0-9]{8}   |
| gameType | [0-9]{1,2} |

**Documented Query Parameters**
| Name | Type |
|:-----|:-----|

---

## edge_skater_shot_location_top_10_now
**URL Template**
`https://api-web.nhle.com/v1/edge/skater-shot-location-top-10/{position}/{category}/{sortBy}/now`

**Documented Path Parameters**
| Name     | Regex |
|:---------|:------|
| position | NA    |
| category | NA    |
| sortBy   | NA    |

**Documented Query Parameters**
| Name | Type |
|:-----|:-----|

---

## edge_skater_shot_speed_detail
**URL Template**
`https://api-web.nhle.com/v1/edge/skater-shot-speed-detail/{playerId}/{season}/{gameType}`

**Documented Path Parameters**
| Name     | Regex      |
|:---------|:-----------|
| playerId | NA         |
| season   | [0-9]{8}   |
| gameType | [0-9]{1,2} |

**Documented Query Parameters**
| Name | Type |
|:-----|:-----|

---

## edge_skater_shot_speed_detail_now
**URL Template**
`https://api-web.nhle.com/v1/edge/skater-shot-speed-detail/{playerId}/now`

**Documented Path Parameters**
| Name     | Regex |
|:---------|:------|
| playerId | NA    |

**Documented Query Parameters**
| Name | Type |
|:-----|:-----|

---

## edge_skater_shot_speed_top_10
**URL Template**
`https://api-web.nhle.com/v1/edge/skater-shot-speed-top-10/{positions}/{sortBy}/{season}/{gameType}`

**Documented Path Parameters**
| Name      | Regex      |
|:----------|:-----------|
| positions | NA         |
| sortBy    | NA         |
| season    | [0-9]{8}   |
| gameType  | [0-9]{1,2} |

**Documented Query Parameters**
| Name | Type |
|:-----|:-----|

---

## edge_skater_shot_speed_top_10_now
**URL Template**
`https://api-web.nhle.com/v1/edge/skater-shot-speed-top-10/{positions}/{sortBy}/now`

**Documented Path Parameters**
| Name      | Regex |
|:----------|:------|
| positions | NA    |
| sortBy    | NA    |

**Documented Query Parameters**
| Name | Type |
|:-----|:-----|

---

## edge_skater_skating_distance_detail
**URL Template**
`https://api-web.nhle.com/v1/edge/skater-skating-distance-detail/{playerId}/{season}/{gameType}`

**Documented Path Parameters**
| Name     | Regex      |
|:---------|:-----------|
| playerId | NA         |
| season   | [0-9]{8}   |
| gameType | [0-9]{1,2} |

**Documented Query Parameters**
| Name | Type |
|:-----|:-----|

---

## edge_skater_skating_distance_detail_now
**URL Template**
`https://api-web.nhle.com/v1/edge/skater-skating-distance-detail/{playerId}/now`

**Documented Path Parameters**
| Name     | Regex |
|:---------|:------|
| playerId | NA    |

**Documented Query Parameters**
| Name | Type |
|:-----|:-----|

---

## edge_skater_skating_speed_detail
**URL Template**
`https://api-web.nhle.com/v1/edge/skater-skating-speed-detail/{playerId}/{season}/{gameType}`

**Documented Path Parameters**
| Name     | Regex      |
|:---------|:-----------|
| playerId | NA         |
| season   | [0-9]{8}   |
| gameType | [0-9]{1,2} |

**Documented Query Parameters**
| Name | Type |
|:-----|:-----|

---

## edge_skater_skating_speed_detail_now
**URL Template**
`https://api-web.nhle.com/v1/edge/skater-skating-speed-detail/{playerId}/now`

**Documented Path Parameters**
| Name     | Regex |
|:---------|:------|
| playerId | NA    |

**Documented Query Parameters**
| Name | Type |
|:-----|:-----|

---

## edge_skater_speed_top_10
**URL Template**
`https://api-web.nhle.com/v1/edge/skater-speed-top-10/{positions}/{sortBy}/{season}/{gameType}`

**Documented Path Parameters**
| Name      | Regex      |
|:----------|:-----------|
| positions | NA         |
| sortBy    | NA         |
| season    | [0-9]{8}   |
| gameType  | [0-9]{1,2} |

**Documented Query Parameters**
| Name | Type |
|:-----|:-----|

---

## edge_skater_speed_top_10_now
**URL Template**
`https://api-web.nhle.com/v1/edge/skater-speed-top-10/{positions}/{sortBy}/now`

**Documented Path Parameters**
| Name      | Regex |
|:----------|:------|
| positions | NA    |
| sortBy    | NA    |

**Documented Query Parameters**
| Name | Type |
|:-----|:-----|

---

## edge_skater_zone_time
**URL Template**
`https://api-web.nhle.com/v1/edge/skater-zone-time/{playerId}/{season}/{gameType}`

**Documented Path Parameters**
| Name     | Regex      |
|:---------|:-----------|
| playerId | NA         |
| season   | [0-9]{8}   |
| gameType | [0-9]{1,2} |

**Documented Query Parameters**
| Name | Type |
|:-----|:-----|

---

## edge_skater_zone_time_now
**URL Template**
`https://api-web.nhle.com/v1/edge/skater-zone-time/{playerId}/now`

**Documented Path Parameters**
| Name     | Regex |
|:---------|:------|
| playerId | NA    |

**Documented Query Parameters**
| Name | Type |
|:-----|:-----|

---

## edge_skater_zone_time_top_10
**URL Template**
`https://api-web.nhle.com/v1/edge/skater-zone-time-top-10/{positions}/{strength}/{sortBy}/{season}/{gameType}`

**Documented Path Parameters**
| Name      | Regex      |
|:----------|:-----------|
| positions | NA         |
| strength  | NA         |
| sortBy    | NA         |
| season    | [0-9]{8}   |
| gameType  | [0-9]{1,2} |

**Documented Query Parameters**
| Name | Type |
|:-----|:-----|

---

## edge_skater_zone_time_top_10_now
**URL Template**
`https://api-web.nhle.com/v1/edge/skater-zone-time-top-10/{positions}/{strength}/{sortBy}/now`

**Documented Path Parameters**
| Name      | Regex |
|:----------|:------|
| positions | NA    |
| strength  | NA    |
| sortBy    | NA    |

**Documented Query Parameters**
| Name | Type |
|:-----|:-----|

---

## skater_stats_leaders
**URL Template**
`https://api-web.nhle.com/v1/skater-stats-leaders/{season}/{gameType}`

**Documented Path Parameters**
| Name     | Regex      |
|:---------|:-----------|
| season   | [0-9]{8}   |
| gameType | [0-9]{1,2} |

**Documented Query Parameters**
| Name       | Type   |
|:-----------|:-------|
| categories | string |
| limit      | int    |

---

## skater_stats_leaders_current
**URL Template**
`https://api-web.nhle.com/v1/skater-stats-leaders/current`

**Documented Path Parameters**
| Name | Regex |
|:-----|:------|

**Documented Query Parameters**
| Name       | Type   |
|:-----------|:-------|
| categories | string |
| limit      | int    |

---

# Goalie

## cat_edge_goalie_detail
**URL Template**
`https://api-web.nhle.com/v1/cat/edge/goalie-detail/{playerId}/{season}/{gameType}`

**Documented Path Parameters**
| Name     | Regex      |
|:---------|:-----------|
| playerId | NA         |
| season   | [0-9]{8}   |
| gameType | [0-9]{1,2} |

**Documented Query Parameters**
| Name | Type |
|:-----|:-----|

---

## cat_edge_goalie_detail_now
**URL Template**
`https://api-web.nhle.com/v1/cat/edge/goalie-detail/{playerId}/now`

**Documented Path Parameters**
| Name     | Regex |
|:---------|:------|
| playerId | NA    |

**Documented Query Parameters**
| Name | Type |
|:-----|:-----|

---

## edge_goalie_5v5_detail
**URL Template**
`https://api-web.nhle.com/v1/edge/goalie-5v5-detail/{playerId}/{season}/{gameType}`

**Documented Path Parameters**
| Name     | Regex      |
|:---------|:-----------|
| playerId | NA         |
| season   | [0-9]{8}   |
| gameType | [0-9]{1,2} |

**Documented Query Parameters**
| Name | Type |
|:-----|:-----|

---

## edge_goalie_5v5_detail_now
**URL Template**
`https://api-web.nhle.com/v1/edge/goalie-5v5-detail/{playerId}/now`

**Documented Path Parameters**
| Name     | Regex |
|:---------|:------|
| playerId | NA    |

**Documented Query Parameters**
| Name | Type |
|:-----|:-----|

---

## edge_goalie_5v5_top_10
**URL Template**
`https://api-web.nhle.com/v1/edge/goalie-5v5-top-10/{sortBy}/{season}/{gameType}`

**Documented Path Parameters**
| Name     | Regex      |
|:---------|:-----------|
| sortBy   | NA         |
| season   | [0-9]{8}   |
| gameType | [0-9]{1,2} |

**Documented Query Parameters**
| Name | Type |
|:-----|:-----|

---

## edge_goalie_5v5_top_10_now
**URL Template**
`https://api-web.nhle.com/v1/edge/goalie-5v5-top-10/{sortBy}/now`

**Documented Path Parameters**
| Name   | Regex |
|:-------|:------|
| sortBy | NA    |

**Documented Query Parameters**
| Name | Type |
|:-----|:-----|

---

## edge_goalie_comparison
**URL Template**
`https://api-web.nhle.com/v1/edge/goalie-comparison/{playerId}/{season}/{gameType}`

**Documented Path Parameters**
| Name     | Regex      |
|:---------|:-----------|
| playerId | NA         |
| season   | [0-9]{8}   |
| gameType | [0-9]{1,2} |

**Documented Query Parameters**
| Name | Type |
|:-----|:-----|

---

## edge_goalie_comparison_now
**URL Template**
`https://api-web.nhle.com/v1/edge/goalie-comparison/{playerId}/now`

**Documented Path Parameters**
| Name     | Regex |
|:---------|:------|
| playerId | NA    |

**Documented Query Parameters**
| Name | Type |
|:-----|:-----|

---

## edge_goalie_detail
**URL Template**
`https://api-web.nhle.com/v1/edge/goalie-detail/{playerId}/{season}/{gameType}`

**Documented Path Parameters**
| Name     | Regex      |
|:---------|:-----------|
| playerId | NA         |
| season   | [0-9]{8}   |
| gameType | [0-9]{1,2} |

**Documented Query Parameters**
| Name | Type |
|:-----|:-----|

---

## edge_goalie_detail_now
**URL Template**
`https://api-web.nhle.com/v1/edge/goalie-detail/{playerId}/now`

**Documented Path Parameters**
| Name     | Regex |
|:---------|:------|
| playerId | NA    |

**Documented Query Parameters**
| Name | Type |
|:-----|:-----|

---

## edge_goalie_edge_save_pctg_top_10
**URL Template**
`https://api-web.nhle.com/v1/edge/goalie-edge-save-pctg-top-10/{sortBy}/{season}/{gameType}`

**Documented Path Parameters**
| Name     | Regex      |
|:---------|:-----------|
| sortBy   | NA         |
| season   | [0-9]{8}   |
| gameType | [0-9]{1,2} |

**Documented Query Parameters**
| Name | Type |
|:-----|:-----|

---

## edge_goalie_edge_save_pctg_top_10_now
**URL Template**
`https://api-web.nhle.com/v1/edge/goalie-edge-save-pctg-top-10/{sortBy}/now`

**Documented Path Parameters**
| Name   | Regex |
|:-------|:------|
| sortBy | NA    |

**Documented Query Parameters**
| Name | Type |
|:-----|:-----|

---

## edge_goalie_landing
**URL Template**
`https://api-web.nhle.com/v1/edge/goalie-landing/{season}/{gameType}`

**Documented Path Parameters**
| Name     | Regex |
|:---------|:------|
| season   | NA    |
| gameType | NA    |

**Documented Query Parameters**
| Name | Type |
|:-----|:-----|

---

## edge_goalie_landing_now
**URL Template**
`https://api-web.nhle.com/v1/edge/goalie-landing/now`

**Documented Path Parameters**
| Name | Regex |
|:-----|:------|

**Documented Query Parameters**
| Name | Type |
|:-----|:-----|

---

## edge_goalie_save_percentage_detail
**URL Template**
`https://api-web.nhle.com/v1/edge/goalie-save-percentage-detail/{playerId}/{season}/{gameType}`

**Documented Path Parameters**
| Name     | Regex      |
|:---------|:-----------|
| playerId | NA         |
| season   | [0-9]{8}   |
| gameType | [0-9]{1,2} |

**Documented Query Parameters**
| Name | Type |
|:-----|:-----|

---

## edge_goalie_save_percentage_detail_now
**URL Template**
`https://api-web.nhle.com/v1/edge/goalie-save-percentage-detail/{playerId}/now`

**Documented Path Parameters**
| Name     | Regex |
|:---------|:------|
| playerId | NA    |

**Documented Query Parameters**
| Name | Type |
|:-----|:-----|

---

## edge_goalie_shot_location_detail
**URL Template**
`https://api-web.nhle.com/v1/edge/goalie-shot-location-detail/{playerId}/{season}/{gameType}`

**Documented Path Parameters**
| Name     | Regex      |
|:---------|:-----------|
| playerId | NA         |
| season   | [0-9]{8}   |
| gameType | [0-9]{1,2} |

**Documented Query Parameters**
| Name | Type |
|:-----|:-----|

---

## edge_goalie_shot_location_detail_now
**URL Template**
`https://api-web.nhle.com/v1/edge/goalie-shot-location-detail/{playerId}/now`

**Documented Path Parameters**
| Name     | Regex |
|:---------|:------|
| playerId | NA    |

**Documented Query Parameters**
| Name | Type |
|:-----|:-----|

---

## edge_goalie_shot_location_top_10
**URL Template**
`https://api-web.nhle.com/v1/edge/goalie-shot-location-top-10/{category}/{sortBy}/{season}/{gameType}`

**Documented Path Parameters**
| Name     | Regex      |
|:---------|:-----------|
| category | NA         |
| sortBy   | NA         |
| season   | [0-9]{8}   |
| gameType | [0-9]{1,2} |

**Documented Query Parameters**
| Name | Type |
|:-----|:-----|

---

## edge_goalie_shot_location_top_10_now
**URL Template**
`https://api-web.nhle.com/v1/edge/goalie-shot-location-top-10/{category}/{sortBy}/now`

**Documented Path Parameters**
| Name     | Regex |
|:---------|:------|
| category | NA    |
| sortBy   | NA    |

**Documented Query Parameters**
| Name | Type |
|:-----|:-----|

---

## goalie_stats_leaders
**URL Template**
`https://api-web.nhle.com/v1/goalie-stats-leaders/{season}/{gameType}`

**Documented Path Parameters**
| Name     | Regex      |
|:---------|:-----------|
| season   | [0-9]{8}   |
| gameType | [0-9]{1,2} |

**Documented Query Parameters**
| Name       | Type   |
|:-----------|:-------|
| categories | string |
| limit      | int    |

---

## goalie_stats_leaders_current
**URL Template**
`https://api-web.nhle.com/v1/goalie-stats-leaders/current`

**Documented Path Parameters**
| Name | Regex |
|:-----|:------|

**Documented Query Parameters**
| Name       | Type   |
|:-----------|:-------|
| categories | string |
| limit      | int    |

---

# Game

## gamecenter_boxscore
**URL Template**
`https://api-web.nhle.com/v1/gamecenter/{gameId}/boxscore`

**Documented Path Parameters**
| Name   | Regex |
|:-------|:------|
| gameId | \d+   |

**Documented Query Parameters**
| Name | Type |
|:-----|:-----|

---

## gamecenter_landing
**URL Template**
`https://api-web.nhle.com/v1/gamecenter/{gameId}/landing`

**Documented Path Parameters**
| Name   | Regex |
|:-------|:------|
| gameId | \d+   |

**Documented Query Parameters**
| Name | Type |
|:-----|:-----|

---

## gamecenter_play_by_play
**URL Template**
`https://api-web.nhle.com/v1/gamecenter/{gameId}/play-by-play`

**Documented Path Parameters**
| Name   | Regex |
|:-------|:------|
| gameId | \d+   |

**Documented Query Parameters**
| Name | Type |
|:-----|:-----|

---

## gamecenter_right_rail
**URL Template**
`https://api-web.nhle.com/v1/gamecenter/{gameId}/right-rail`

**Documented Path Parameters**
| Name   | Regex |
|:-------|:------|
| gameId | \d+   |

**Documented Query Parameters**
| Name | Type |
|:-----|:-----|

---

## meta_game
**URL Template**
`https://api-web.nhle.com/v1/meta/game/{gameId}`

**Documented Path Parameters**
| Name   | Regex |
|:-------|:------|
| gameId | \d+   |

**Documented Query Parameters**
| Name | Type |
|:-----|:-----|

---

## score
**URL Template**
`https://api-web.nhle.com/v1/score/{date}`

**Documented Path Parameters**
| Name | Regex                      |
|:-----|:---------------------------|
| date | [0-9]{4}-[0-9]{2}-[0-9]{2} |

**Documented Query Parameters**
| Name | Type |
|:-----|:-----|

---

## score_now
**URL Template**
`https://api-web.nhle.com/v1/score/now`

**Documented Path Parameters**
| Name | Regex |
|:-----|:------|

**Documented Query Parameters**
| Name | Type |
|:-----|:-----|

---

## scoreboard
**URL Template**
`https://api-web.nhle.com/v1/scoreboard/{date}`

**Documented Path Parameters**
| Name | Regex                      |
|:-----|:---------------------------|
| date | [0-9]{4}-[0-9]{2}-[0-9]{2} |

**Documented Query Parameters**
| Name | Type |
|:-----|:-----|

---

## scoreboard_now
**URL Template**
`https://api-web.nhle.com/v1/scoreboard/now`

**Documented Path Parameters**
| Name | Regex |
|:-----|:------|

**Documented Query Parameters**
| Name | Type |
|:-----|:-----|

---

## wsc_game_story
**URL Template**
`https://api-web.nhle.com/v1/wsc/game-story/{gameId}`

**Documented Path Parameters**
| Name   | Regex |
|:-------|:------|
| gameId | \d+   |

**Documented Query Parameters**
| Name | Type |
|:-----|:-----|

---

## wsc_play_by_play
**URL Template**
`https://api-web.nhle.com/v1/wsc/play-by-play/{gameId}`

**Documented Path Parameters**
| Name   | Regex |
|:-------|:------|
| gameId | \d+   |

**Documented Query Parameters**
| Name | Type |
|:-----|:-----|

---

## partner_game_now
**URL Template**
`https://api-web.nhle.com/v1/partner-game/{countryCode}/now`

**Documented Path Parameters**
| Name        | Regex |
|:------------|:------|
| countryCode | NA    |

**Documented Query Parameters**
| Name | Type |
|:-----|:-----|

---

# Event

## ppt_replay
**URL Template**
`https://api-web.nhle.com/v1/ppt-replay/{gameId}/{eventNumber}`

**Documented Path Parameters**
| Name        | Regex |
|:------------|:------|
| gameId      | NA    |
| eventNumber | NA    |

**Documented Query Parameters**
| Name | Type |
|:-----|:-----|

---

## ppt_replay_goal
**URL Template**
`https://api-web.nhle.com/v1/ppt-replay/goal/{gameId}/{eventNumber}`

**Documented Path Parameters**
| Name        | Regex |
|:------------|:------|
| gameId      | NA    |
| eventNumber | NA    |

**Documented Query Parameters**
| Name | Type |
|:-----|:-----|

---

# Playoff

## meta_playoff_series
**URL Template**
`https://api-web.nhle.com/v1/meta/playoff-series/{year}/{seriesLetter}`

**Documented Path Parameters**
| Name         | Regex |
|:-------------|:------|
| year         | NA    |
| seriesLetter | NA    |

**Documented Query Parameters**
| Name | Type |
|:-----|:-----|

---

## playoff_bracket
**URL Template**
`https://api-web.nhle.com/v1/playoff-bracket/{year}`

**Documented Path Parameters**
| Name | Regex    |
|:-----|:---------|
| year | [0-9]{4} |

**Documented Query Parameters**
| Name | Type |
|:-----|:-----|

---

## playoff_series_carousel
**URL Template**
`https://api-web.nhle.com/v1/playoff-series/carousel/{season}`

**Documented Path Parameters**
| Name   | Regex    |
|:-------|:---------|
| season | [0-9]{8} |

**Documented Query Parameters**
| Name | Type |
|:-----|:-----|

---

## schedule_playoff_series
**URL Template**
`https://api-web.nhle.com/v1/schedule/playoff-series/{season}/{seriesLetter}`

**Documented Path Parameters**
| Name         | Regex    |
|:-------------|:---------|
| season       | [0-9]{8} |
| seriesLetter | \w       |

**Documented Query Parameters**
| Name | Type |
|:-----|:-----|

---

# Draft

## draft_picks
**URL Template**
`https://api-web.nhle.com/v1/draft/picks/{year}/{round}`

**Documented Path Parameters**
| Name  | Regex      |
|:------|:-----------|
| year  | [0-9]{4}   |
| round | [0-9]{1,2} |

**Documented Query Parameters**
| Name | Type |
|:-----|:-----|

---

## draft_picks_all
**URL Template**
`https://api-web.nhle.com/v1/draft/picks/{year}/all`

**Documented Path Parameters**
| Name | Regex    |
|:-----|:---------|
| year | [0-9]{4} |

**Documented Query Parameters**
| Name | Type |
|:-----|:-----|

---

## draft_picks_now
**URL Template**
`https://api-web.nhle.com/v1/draft/picks/now`

**Documented Path Parameters**
| Name | Regex |
|:-----|:------|

**Documented Query Parameters**
| Name | Type |
|:-----|:-----|

---

## draft_rankings
**URL Template**
`https://api-web.nhle.com/v1/draft/rankings/{year}/{rankingCategory}`

**Documented Path Parameters**
| Name            | Regex |
|:----------------|:------|
| year            | NA    |
| rankingCategory | NA    |

**Documented Query Parameters**
| Name | Type |
|:-----|:-----|

---

## draft_rankings_now
**URL Template**
`https://api-web.nhle.com/v1/draft/rankings/now`

**Documented Path Parameters**
| Name | Regex |
|:-----|:------|

**Documented Query Parameters**
| Name | Type |
|:-----|:-----|

---

## draft_tracker_picks_now
**URL Template**
`https://api-web.nhle.com/v1/draft-tracker/picks/now`

**Documented Path Parameters**
| Name | Regex |
|:-----|:------|

**Documented Query Parameters**
| Name | Type |
|:-----|:-----|

---

# Other

## location
**URL Template**
`https://api-web.nhle.com/v1/location`

**Documented Path Parameters**
| Name | Regex |
|:-----|:------|

**Documented Query Parameters**
| Name | Type |
|:-----|:-----|

---

## network_tv_schedule
**URL Template**
`https://api-web.nhle.com/v1/network/tv-schedule/{date}`

**Documented Path Parameters**
| Name | Regex                      |
|:-----|:---------------------------|
| date | [0-9]{4}-[0-9]{2}-[0-9]{2} |

**Documented Query Parameters**
| Name | Type |
|:-----|:-----|

---

## network_tv_schedule_now
**URL Template**
`https://api-web.nhle.com/v1/network/tv-schedule/now`

**Documented Path Parameters**
| Name | Regex |
|:-----|:------|

**Documented Query Parameters**
| Name | Type |
|:-----|:-----|

---

## partner_game_now
**URL Template**
`https://api-web.nhle.com/v1/partner-game/{countryCode}/now`

**Documented Path Parameters**
| Name        | Regex |
|:------------|:------|
| countryCode | NA    |

**Documented Query Parameters**
| Name | Type |
|:-----|:-----|

---

## postal_lookup
**URL Template**
`https://api-web.nhle.com/v1/postal-lookup/{postalCode}`

**Documented Path Parameters**
| Name       | Regex |
|:-----------|:------|
| postalCode | NA    |

**Documented Query Parameters**
| Name | Type |
|:-----|:-----|

---

## smartlinks
**URL Template**
`https://api-web.nhle.com/v1/smartlinks`

**Documented Path Parameters**
| Name | Regex |
|:-----|:------|

**Documented Query Parameters**
| Name   | Type   |
|:-------|:-------|
| handle | string |

---

## where_to_watch
**URL Template**
`https://api-web.nhle.com/v1/where-to-watch`

**Documented Path Parameters**
| Name | Regex |
|:-----|:------|

**Documented Query Parameters**
| Name    | Type   |
|:--------|:-------|
| include | string |