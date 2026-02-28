# League

## schedule
**URL Template**
`https://api-web.nhle.com/v1/schedule/{date}`

**Path Parameters**
| Name | Regex                      |
|:-----|:---------------------------|
| date | [0-9]{4}-[0-9]{2}-[0-9]{2} |

---

## schedule_now
**URL Template**
`https://api-web.nhle.com/v1/schedule/now`

---

## schedule_calendar
**URL Template**
`https://api-web.nhle.com/v1/schedule-calendar/{date}`

**Path Parameters**
| Name | Regex                      |
|:-----|:---------------------------|
| date | [0-9]{4}-[0-9]{2}-[0-9]{2} |

---

## schedule_calendar_now
**URL Template**
`https://api-web.nhle.com/v1/schedule-calendar/now`

---

## season
**URL Template**
`https://api-web.nhle.com/v1/season`

---

## standings
**URL Template**
`https://api-web.nhle.com/v1/standings/{date}`

**Path Parameters**
| Name | Regex                      |
|:-----|:---------------------------|
| date | [0-9]{4}-[0-9]{2}-[0-9]{2} |

---

## standings_now
**URL Template**
`https://api-web.nhle.com/v1/standings/now`

---

## standings_season
**URL Template**
`https://api-web.nhle.com/v1/standings-season`

---

# Team

## club_schedule_month
**URL Template**
`https://api-web.nhle.com/v1/club-schedule/{team}/month/{month}`

**Path Parameters**
| Name  | Regex             |
|:------|:------------------|
| team  | \w{3}             |
| month | [0-9]{4}-[0-9]{2} |

---

## club_schedule_month_now
**URL Template**
`https://api-web.nhle.com/v1/club-schedule/{team}/month/now`

**Path Parameters**
| Name | Regex |
|:-----|:------|
| team | \w{3} |

---

## club_schedule_season
**URL Template**
`https://api-web.nhle.com/v1/club-schedule-season/{team}/{season}`

**Path Parameters**
| Name   | Regex    |
|:-------|:---------|
| team   | \w{3}    |
| season | [0-9]{8} |

---

## club_schedule_season_now
**URL Template**
`https://api-web.nhle.com/v1/club-schedule-season/{team}/now`

**Path Parameters**
| Name | Regex |
|:-----|:------|
| team | \w{3} |

---

## club_schedule_week
**URL Template**
`https://api-web.nhle.com/v1/club-schedule/{team}/week/{date}`

**Path Parameters**
| Name | Regex                      |
|:-----|:---------------------------|
| team | \w{3}                      |
| date | [0-9]{4}-[0-9]{2}-[0-9]{2} |

---

## club_schedule_week_now
**URL Template**
`https://api-web.nhle.com/v1/club-schedule/{team}/week/now`

**Path Parameters**
| Name | Regex |
|:-----|:------|
| team | \w{3} |

---

## club_stats
**URL Template**
`https://api-web.nhle.com/v1/club-stats/{team}/{season}/{gameType}`

**Path Parameters**
| Name     | Regex      |
|:---------|:-----------|
| team     | \w{3}      |
| season   | [0-9]{8}   |
| gameType | [0-9]{1,2} |

---

## club_stats_now
**URL Template**
`https://api-web.nhle.com/v1/club-stats/{team}/now`

**Path Parameters**
| Name | Regex |
|:-----|:------|
| team | \w{3} |

---

## club_stats_season
**URL Template**
`https://api-web.nhle.com/v1/club-stats-season/{team}`

**Path Parameters**
| Name | Regex |
|:-----|:------|
| team | \w{3} |

---

## edge_team_detail
**URL Template**
`https://api-web.nhle.com/v1/edge/team-detail/{teamId}/{season}/{gameType}`

**Path Parameters**
| Name     | Regex      |
|:---------|:-----------|
| teamId   | NA         |
| season   | [0-9]{8}   |
| gameType | [0-9]{1,2} |

---

## edge_team_detail_now
**URL Template**
`https://api-web.nhle.com/v1/edge/team-detail/{teamId}/now`

**Path Parameters**
| Name   | Regex |
|:-------|:------|
| teamId | NA    |

---

## edge_team_landing
**URL Template**
`https://api-web.nhle.com/v1/edge/team-landing/{season}/{gameType}`

**Path Parameters**
| Name     | Regex      |
|:---------|:-----------|
| season   | [0-9]{8}   |
| gameType | [0-9]{1,2} |

---

## edge_team_landing_now
**URL Template**
`https://api-web.nhle.com/v1/edge/team-landing/now`

---

## edge_team_shot_location_detail
**URL Template**
`https://api-web.nhle.com/v1/edge/team-shot-location-detail/{teamId}/{season}/{gameType}`

**Path Parameters**
| Name     | Regex      |
|:---------|:-----------|
| teamId   | NA         |
| season   | [0-9]{8}   |
| gameType | [0-9]{1,2} |

---

## edge_team_shot_location_detail_now
**URL Template**
`https://api-web.nhle.com/v1/edge/team-shot-location-detail/{teamId}/now`

**Path Parameters**
| Name   | Regex |
|:-------|:------|
| teamId | NA    |

---

## edge_team_shot_location_top_10
**URL Template**
`https://api-web.nhle.com/v1/edge/team-shot-location-top-10/{position}/{category}/{sortBy}/{season}/{gameType}`

**Path Parameters**
| Name     | Regex      |
|:---------|:-----------|
| position | NA         |
| category | NA         |
| sortBy   | NA         |
| season   | [0-9]{8}   |
| gameType | [0-9]{1,2} |

---

## edge_team_shot_location_top_10_now
**URL Template**
`https://api-web.nhle.com/v1/edge/team-shot-location-top-10/{position}/{category}/{sortBy}/now`

**Path Parameters**
| Name     | Regex |
|:---------|:------|
| position | NA    |
| category | NA    |
| sortBy   | NA    |

---

## edge_team_shot_speed_detail
**URL Template**
`https://api-web.nhle.com/v1/edge/team-shot-speed-detail/{teamId}/{season}/{gameType}`

**Path Parameters**
| Name     | Regex      |
|:---------|:-----------|
| teamId   | NA         |
| season   | [0-9]{8}   |
| gameType | [0-9]{1,2} |

---

## edge_team_shot_speed_detail_now
**URL Template**
`https://api-web.nhle.com/v1/edge/team-shot-speed-detail/{teamId}/now`

**Path Parameters**
| Name   | Regex |
|:-------|:------|
| teamId | NA    |

---

## edge_team_skating_distance_detail
**URL Template**
`https://api-web.nhle.com/v1/edge/team-skating-distance-detail/{teamId}/{season}/{gameType}`

**Path Parameters**
| Name     | Regex      |
|:---------|:-----------|
| teamId   | NA         |
| season   | [0-9]{8}   |
| gameType | [0-9]{1,2} |

---

## edge_team_skating_distance_detail_now
**URL Template**
`https://api-web.nhle.com/v1/edge/team-skating-distance-detail/{teamId}/now`

**Path Parameters**
| Name   | Regex |
|:-------|:------|
| teamId | NA    |

---

## edge_team_skating_distance_top_10
**URL Template**
`https://api-web.nhle.com/v1/edge/team-skating-distance-top-10/{positions}/{strength}/{sortBy}/{season}/{gameType}`

**Path Parameters**
| Name      | Regex      |
|:----------|:-----------|
| positions | NA         |
| strength  | NA         |
| sortBy    | NA         |
| season    | [0-9]{8}   |
| gameType  | [0-9]{1,2} |

---

## edge_team_skating_distance_top_10_now
**URL Template**
`https://api-web.nhle.com/v1/edge/team-skating-distance-top-10/{positions}/{strength}/{sortBy}/now`

**Path Parameters**
| Name      | Regex |
|:----------|:------|
| positions | NA    |
| strength  | NA    |
| sortBy    | NA    |

---

## edge_team_skating_speed_detail
**URL Template**
`https://api-web.nhle.com/v1/edge/team-skating-speed-detail/{teamId}/{season}/{gameType}`

**Path Parameters**
| Name     | Regex      |
|:---------|:-----------|
| teamId   | NA         |
| season   | [0-9]{8}   |
| gameType | [0-9]{1,2} |

---

## edge_team_skating_speed_detail_now
**URL Template**
`https://api-web.nhle.com/v1/edge/team-skating-speed-detail/{teamId}/now`

**Path Parameters**
| Name   | Regex |
|:-------|:------|
| teamId | NA    |

---

## edge_team_skating_speed_top_10
**URL Template**
`https://api-web.nhle.com/v1/edge/team-skating-speed-top-10/{positions}/{sortBy}/{season}/{gameType}`

**Path Parameters**
| Name      | Regex      |
|:----------|:-----------|
| positions | NA         |
| sortBy    | NA         |
| season    | [0-9]{8}   |
| gameType  | [0-9]{1,2} |

---

## edge_team_skating_speed_top_10_now
**URL Template**
`https://api-web.nhle.com/v1/edge/team-skating-speed-top-10/{positions}/{sortBy}/now`

**Path Parameters**
| Name      | Regex |
|:----------|:------|
| positions | NA    |
| sortBy    | NA    |

---

## edge_team_zone_time_details
**URL Template**
`https://api-web.nhle.com/v1/edge/team-zone-time-details/{teamId}/{season}/{gameType}`

**Path Parameters**
| Name     | Regex      |
|:---------|:-----------|
| teamId   | NA         |
| season   | [0-9]{8}   |
| gameType | [0-9]{1,2} |

---

## edge_team_zone_time_details_now
**URL Template**
`https://api-web.nhle.com/v1/edge/team-zone-time-details/{teamId}/now`

**Path Parameters**
| Name   | Regex |
|:-------|:------|
| teamId | NA    |

---

## edge_team_zone_time_top_10
**URL Template**
`https://api-web.nhle.com/v1/edge/team-zone-time-top-10/{strength}/{sortBy}/{season}/{gameType}`

**Path Parameters**
| Name     | Regex      |
|:---------|:-----------|
| strength | NA         |
| sortBy   | NA         |
| season   | [0-9]{8}   |
| gameType | [0-9]{1,2} |

---

## edge_team_zone_time_top_10_now
**URL Template**
`https://api-web.nhle.com/v1/edge/team-zone-time-top-10/{strength}/{sortBy}/now`

**Path Parameters**
| Name     | Regex |
|:---------|:------|
| strength | NA    |
| sortBy   | NA    |

---

## roster
**URL Template**
`https://api-web.nhle.com/v1/roster/{team}/{season}`

**Path Parameters**
| Name   | Regex    |
|:-------|:---------|
| team   | \w{3}    |
| season | [0-9]{8} |

---

## roster_current
**URL Template**
`https://api-web.nhle.com/v1/roster/{team}/current`

**Path Parameters**
| Name | Regex |
|:-----|:------|
| team | \w{3} |

---

## roster_season
**URL Template**
`https://api-web.nhle.com/v1/roster-season/{team}`

**Path Parameters**
| Name | Regex |
|:-----|:------|
| team | \w{3} |

---

## prospects
**URL Template**
`https://api-web.nhle.com/v1/prospects/{team}`

**Path Parameters**
| Name | Regex |
|:-----|:------|
| team | \w{3} |

---

## scoreboard_team_now
**URL Template**
`https://api-web.nhle.com/v1/scoreboard/{team}/now`

**Path Parameters**
| Name | Regex |
|:-----|:------|
| team | \w{3} |

---

# Player

## player_game_log
**URL Template**
`https://api-web.nhle.com/v1/player/{playerId}/game-log/{season}/{gameType}`

**Path Parameters**
| Name     | Regex      |
|:---------|:-----------|
| playerId | NA         |
| season   | [0-9]{8}   |
| gameType | [0-9]{1,2} |

---

## player_game_log_now
**URL Template**
`https://api-web.nhle.com/v1/player/{playerId}/game-log/now`

**Path Parameters**
| Name     | Regex |
|:---------|:------|
| playerId | NA    |

---

## player_landing
**URL Template**
`https://api-web.nhle.com/v1/player/{playerId}/landing`

**Path Parameters**
| Name     | Regex |
|:---------|:------|
| playerId | NA    |

---

## player_spotlight
**URL Template**
`https://api-web.nhle.com/v1/player-spotlight`

---

# Skater

## cat_edge_skater_detail
**URL Template**
`https://api-web.nhle.com/v1/cat/edge/skater-detail/{playerId}/{season}/{gameType}`

**Path Parameters**
| Name     | Regex      |
|:---------|:-----------|
| playerId | NA         |
| season   | [0-9]{8}   |
| gameType | [0-9]{1,2} |

---

## cat_edge_skater_detail_now
**URL Template**
`https://api-web.nhle.com/v1/cat/edge/skater-detail/{playerId}/now`

**Path Parameters**
| Name     | Regex |
|:---------|:------|
| playerId | NA    |

---

## edge_skater_comparison
**URL Template**
`https://api-web.nhle.com/v1/edge/skater-comparison/{playerId}/{season}/{gameType}`

**Path Parameters**
| Name     | Regex |
|:---------|:------|
| playerId | NA    |
| season   | NA    |
| gameType | NA    |

---

## edge_skater_comparison_now
**URL Template**
`https://api-web.nhle.com/v1/edge/skater-comparison/{playerId}/now`

**Path Parameters**
| Name     | Regex |
|:---------|:------|
| playerId | NA    |

---

## edge_skater_detail
**URL Template**
`https://api-web.nhle.com/v1/edge/skater-detail/{playerId}/{season}/{gameType}`

**Path Parameters**
| Name     | Regex      |
|:---------|:-----------|
| playerId | NA         |
| season   | [0-9]{8}   |
| gameType | [0-9]{1,2} |

---

## edge_skater_detail_now
**URL Template**
`https://api-web.nhle.com/v1/edge/skater-detail/{playerId}/now`

**Path Parameters**
| Name     | Regex |
|:---------|:------|
| playerId | NA    |

---

## edge_skater_distance_top_10
**URL Template**
`https://api-web.nhle.com/v1/edge/skater-distance-top-10/{positions}/{strength}/{sortBy}/{season}/{gameType}`

**Path Parameters**
| Name      | Regex      |
|:----------|:-----------|
| positions | NA         |
| strength  | NA         |
| sortBy    | NA         |
| season    | [0-9]{8}   |
| gameType  | [0-9]{1,2} |

---

## edge_skater_distance_top_10_now
**URL Template**
`https://api-web.nhle.com/v1/edge/skater-distance-top-10/{positions}/{strength}/{sortBy}/now`

**Path Parameters**
| Name      | Regex |
|:----------|:------|
| positions | NA    |
| strength  | NA    |
| sortBy    | NA    |

---

## edge_skater_landing
**URL Template**
`https://api-web.nhle.com/v1/edge/skater-landing/{season}/{gameType}`

**Path Parameters**
| Name     | Regex |
|:---------|:------|
| season   | NA    |
| gameType | NA    |

---

## edge_skater_landing_now
**URL Template**
`https://api-web.nhle.com/v1/edge/skater-landing/now`

---

## edge_skater_shot_location_detail
**URL Template**
`https://api-web.nhle.com/v1/edge/skater-shot-location-detail/{playerId}/{season}/{gameType}`

**Path Parameters**
| Name     | Regex      |
|:---------|:-----------|
| playerId | NA         |
| season   | [0-9]{8}   |
| gameType | [0-9]{1,2} |

---

## edge_skater_shot_location_detail_now
**URL Template**
`https://api-web.nhle.com/v1/edge/skater-shot-location-detail/{playerId}/now`

**Path Parameters**
| Name     | Regex |
|:---------|:------|
| playerId | NA    |

---

## edge_skater_shot_location_top_10
**URL Template**
`https://api-web.nhle.com/v1/edge/skater-shot-location-top-10/{position}/{category}/{sortBy}/{season}/{gameType}`

**Path Parameters**
| Name     | Regex      |
|:---------|:-----------|
| position | NA         |
| category | NA         |
| sortBy   | NA         |
| season   | [0-9]{8}   |
| gameType | [0-9]{1,2} |

---

## edge_skater_shot_location_top_10_now
**URL Template**
`https://api-web.nhle.com/v1/edge/skater-shot-location-top-10/{position}/{category}/{sortBy}/now`

**Path Parameters**
| Name     | Regex |
|:---------|:------|
| position | NA    |
| category | NA    |
| sortBy   | NA    |

---

## edge_skater_shot_speed_detail
**URL Template**
`https://api-web.nhle.com/v1/edge/skater-shot-speed-detail/{playerId}/{season}/{gameType}`

**Path Parameters**
| Name     | Regex      |
|:---------|:-----------|
| playerId | NA         |
| season   | [0-9]{8}   |
| gameType | [0-9]{1,2} |

---

## edge_skater_shot_speed_detail_now
**URL Template**
`https://api-web.nhle.com/v1/edge/skater-shot-speed-detail/{playerId}/now`

**Path Parameters**
| Name     | Regex |
|:---------|:------|
| playerId | NA    |

---

## edge_skater_shot_speed_top_10
**URL Template**
`https://api-web.nhle.com/v1/edge/skater-shot-speed-top-10/{positions}/{sortBy}/{season}/{gameType}`

**Path Parameters**
| Name      | Regex      |
|:----------|:-----------|
| positions | NA         |
| sortBy    | NA         |
| season    | [0-9]{8}   |
| gameType  | [0-9]{1,2} |

---

## edge_skater_shot_speed_top_10_now
**URL Template**
`https://api-web.nhle.com/v1/edge/skater-shot-speed-top-10/{positions}/{sortBy}/now`

**Path Parameters**
| Name      | Regex |
|:----------|:------|
| positions | NA    |
| sortBy    | NA    |

---

## edge_skater_skating_distance_detail
**URL Template**
`https://api-web.nhle.com/v1/edge/skater-skating-distance-detail/{playerId}/{season}/{gameType}`

**Path Parameters**
| Name     | Regex      |
|:---------|:-----------|
| playerId | NA         |
| season   | [0-9]{8}   |
| gameType | [0-9]{1,2} |

---

## edge_skater_skating_distance_detail_now
**URL Template**
`https://api-web.nhle.com/v1/edge/skater-skating-distance-detail/{playerId}/now`

**Path Parameters**
| Name     | Regex |
|:---------|:------|
| playerId | NA    |

---

## edge_skater_skating_speed_detail
**URL Template**
`https://api-web.nhle.com/v1/edge/skater-skating-speed-detail/{playerId}/{season}/{gameType}`

**Path Parameters**
| Name     | Regex      |
|:---------|:-----------|
| playerId | NA         |
| season   | [0-9]{8}   |
| gameType | [0-9]{1,2} |

---

## edge_skater_skating_speed_detail_now
**URL Template**
`https://api-web.nhle.com/v1/edge/skater-skating-speed-detail/{playerId}/now`

**Path Parameters**
| Name     | Regex |
|:---------|:------|
| playerId | NA    |

---

## edge_skater_speed_top_10
**URL Template**
`https://api-web.nhle.com/v1/edge/skater-speed-top-10/{positions}/{sortBy}/{season}/{gameType}`

**Path Parameters**
| Name      | Regex      |
|:----------|:-----------|
| positions | NA         |
| sortBy    | NA         |
| season    | [0-9]{8}   |
| gameType  | [0-9]{1,2} |

---

## edge_skater_speed_top_10_now
**URL Template**
`https://api-web.nhle.com/v1/edge/skater-speed-top-10/{positions}/{sortBy}/now`

**Path Parameters**
| Name      | Regex |
|:----------|:------|
| positions | NA    |
| sortBy    | NA    |

---

## edge_skater_zone_time
**URL Template**
`https://api-web.nhle.com/v1/edge/skater-zone-time/{playerId}/{season}/{gameType}`

**Path Parameters**
| Name     | Regex      |
|:---------|:-----------|
| playerId | NA         |
| season   | [0-9]{8}   |
| gameType | [0-9]{1,2} |

---

## edge_skater_zone_time_now
**URL Template**
`https://api-web.nhle.com/v1/edge/skater-zone-time/{playerId}/now`

**Path Parameters**
| Name     | Regex |
|:---------|:------|
| playerId | NA    |

---

## edge_skater_zone_time_top_10
**URL Template**
`https://api-web.nhle.com/v1/edge/skater-zone-time-top-10/{positions}/{strength}/{sortBy}/{season}/{gameType}`

**Path Parameters**
| Name      | Regex      |
|:----------|:-----------|
| positions | NA         |
| strength  | NA         |
| sortBy    | NA         |
| season    | [0-9]{8}   |
| gameType  | [0-9]{1,2} |

---

## edge_skater_zone_time_top_10_now
**URL Template**
`https://api-web.nhle.com/v1/edge/skater-zone-time-top-10/{positions}/{strength}/{sortBy}/now`

**Path Parameters**
| Name      | Regex |
|:----------|:------|
| positions | NA    |
| strength  | NA    |
| sortBy    | NA    |

---

## skater_stats_leaders
**URL Template**
`https://api-web.nhle.com/v1/skater-stats-leaders/{season}/{gameType}`

**Path Parameters**
| Name     | Regex      |
|:---------|:-----------|
| season   | [0-9]{8}   |
| gameType | [0-9]{1,2} |

**Query Parameters**
| Name       | Type   |
|:-----------|:-------|
| categories | string |
| limit      | int    |

---

## skater_stats_leaders_current
**URL Template**
`https://api-web.nhle.com/v1/skater-stats-leaders/current`

**Query Parameters**
| Name       | Type   |
|:-----------|:-------|
| categories | string |
| limit      | int    |

---

# Goalie

## cat_edge_goalie_detail
**URL Template**
`https://api-web.nhle.com/v1/cat/edge/goalie-detail/{playerId}/{season}/{gameType}`

**Path Parameters**
| Name     | Regex      |
|:---------|:-----------|
| playerId | NA         |
| season   | [0-9]{8}   |
| gameType | [0-9]{1,2} |

---

## cat_edge_goalie_detail_now
**URL Template**
`https://api-web.nhle.com/v1/cat/edge/goalie-detail/{playerId}/now`

**Path Parameters**
| Name     | Regex |
|:---------|:------|
| playerId | NA    |

---

## edge_goalie_5v5_detail
**URL Template**
`https://api-web.nhle.com/v1/edge/goalie-5v5-detail/{playerId}/{season}/{gameType}`

**Path Parameters**
| Name     | Regex      |
|:---------|:-----------|
| playerId | NA         |
| season   | [0-9]{8}   |
| gameType | [0-9]{1,2} |

---

## edge_goalie_5v5_detail_now
**URL Template**
`https://api-web.nhle.com/v1/edge/goalie-5v5-detail/{playerId}/now`

**Path Parameters**
| Name     | Regex |
|:---------|:------|
| playerId | NA    |

---

## edge_goalie_5v5_top_10
**URL Template**
`https://api-web.nhle.com/v1/edge/goalie-5v5-top-10/{sortBy}/{season}/{gameType}`

**Path Parameters**
| Name     | Regex      |
|:---------|:-----------|
| sortBy   | NA         |
| season   | [0-9]{8}   |
| gameType | [0-9]{1,2} |

---

## edge_goalie_5v5_top_10_now
**URL Template**
`https://api-web.nhle.com/v1/edge/goalie-5v5-top-10/{sortBy}/now`

**Path Parameters**
| Name   | Regex |
|:-------|:------|
| sortBy | NA    |

---

## edge_goalie_comparison
**URL Template**
`https://api-web.nhle.com/v1/edge/goalie-comparison/{playerId}/{season}/{gameType}`

**Path Parameters**
| Name     | Regex      |
|:---------|:-----------|
| playerId | NA         |
| season   | [0-9]{8}   |
| gameType | [0-9]{1,2} |

---

## edge_goalie_comparison_now
**URL Template**
`https://api-web.nhle.com/v1/edge/goalie-comparison/{playerId}/now`

**Path Parameters**
| Name     | Regex |
|:---------|:------|
| playerId | NA    |

---

## edge_goalie_detail
**URL Template**
`https://api-web.nhle.com/v1/edge/goalie-detail/{playerId}/{season}/{gameType}`

**Path Parameters**
| Name     | Regex      |
|:---------|:-----------|
| playerId | NA         |
| season   | [0-9]{8}   |
| gameType | [0-9]{1,2} |

---

## edge_goalie_detail_now
**URL Template**
`https://api-web.nhle.com/v1/edge/goalie-detail/{playerId}/now`

**Path Parameters**
| Name     | Regex |
|:---------|:------|
| playerId | NA    |

---

## edge_goalie_edge_save_pctg_top_10
**URL Template**
`https://api-web.nhle.com/v1/edge/goalie-edge-save-pctg-top-10/{sortBy}/{season}/{gameType}`

**Path Parameters**
| Name     | Regex      |
|:---------|:-----------|
| sortBy   | NA         |
| season   | [0-9]{8}   |
| gameType | [0-9]{1,2} |

---

## edge_goalie_edge_save_pctg_top_10_now
**URL Template**
`https://api-web.nhle.com/v1/edge/goalie-edge-save-pctg-top-10/{sortBy}/now`

**Path Parameters**
| Name   | Regex |
|:-------|:------|
| sortBy | NA    |

---

## edge_goalie_landing
**URL Template**
`https://api-web.nhle.com/v1/edge/goalie-landing/{season}/{gameType}`

**Path Parameters**
| Name     | Regex |
|:---------|:------|
| season   | NA    |
| gameType | NA    |

---

## edge_goalie_landing_now
**URL Template**
`https://api-web.nhle.com/v1/edge/goalie-landing/now`

---

## edge_goalie_save_percentage_detail
**URL Template**
`https://api-web.nhle.com/v1/edge/goalie-save-percentage-detail/{playerId}/{season}/{gameType}`

**Path Parameters**
| Name     | Regex      |
|:---------|:-----------|
| playerId | NA         |
| season   | [0-9]{8}   |
| gameType | [0-9]{1,2} |

---

## edge_goalie_save_percentage_detail_now
**URL Template**
`https://api-web.nhle.com/v1/edge/goalie-save-percentage-detail/{playerId}/now`

**Path Parameters**
| Name     | Regex |
|:---------|:------|
| playerId | NA    |

---

## edge_goalie_shot_location_detail
**URL Template**
`https://api-web.nhle.com/v1/edge/goalie-shot-location-detail/{playerId}/{season}/{gameType}`

**Path Parameters**
| Name     | Regex      |
|:---------|:-----------|
| playerId | NA         |
| season   | [0-9]{8}   |
| gameType | [0-9]{1,2} |

---

## edge_goalie_shot_location_detail_now
**URL Template**
`https://api-web.nhle.com/v1/edge/goalie-shot-location-detail/{playerId}/now`

**Path Parameters**
| Name     | Regex |
|:---------|:------|
| playerId | NA    |

---

## edge_goalie_shot_location_top_10
**URL Template**
`https://api-web.nhle.com/v1/edge/goalie-shot-location-top-10/{category}/{sortBy}/{season}/{gameType}`

**Path Parameters**
| Name     | Regex      |
|:---------|:-----------|
| category | NA         |
| sortBy   | NA         |
| season   | [0-9]{8}   |
| gameType | [0-9]{1,2} |

---

## edge_goalie_shot_location_top_10_now
**URL Template**
`https://api-web.nhle.com/v1/edge/goalie-shot-location-top-10/{category}/{sortBy}/now`

**Path Parameters**
| Name     | Regex |
|:---------|:------|
| category | NA    |
| sortBy   | NA    |

---

## goalie_stats_leaders
**URL Template**
`https://api-web.nhle.com/v1/goalie-stats-leaders/{season}/{gameType}`

**Path Parameters**
| Name     | Regex      |
|:---------|:-----------|
| season   | [0-9]{8}   |
| gameType | [0-9]{1,2} |

**Query Parameters**
| Name       | Type   |
|:-----------|:-------|
| categories | string |
| limit      | int    |

---

## goalie_stats_leaders_current
**URL Template**
`https://api-web.nhle.com/v1/goalie-stats-leaders/current`

**Query Parameters**
| Name       | Type   |
|:-----------|:-------|
| categories | string |
| limit      | int    |

---

# Game

## gamecenter_boxscore
**URL Template**
`https://api-web.nhle.com/v1/gamecenter/{gameId}/boxscore`

**Path Parameters**
| Name   | Regex |
|:-------|:------|
| gameId | \d+   |

---

## gamecenter_landing
**URL Template**
`https://api-web.nhle.com/v1/gamecenter/{gameId}/landing`

**Path Parameters**
| Name   | Regex |
|:-------|:------|
| gameId | \d+   |

---

## gamecenter_play_by_play
**URL Template**
`https://api-web.nhle.com/v1/gamecenter/{gameId}/play-by-play`

**Path Parameters**
| Name   | Regex |
|:-------|:------|
| gameId | \d+   |

---

## gamecenter_right_rail
**URL Template**
`https://api-web.nhle.com/v1/gamecenter/{gameId}/right-rail`

**Path Parameters**
| Name   | Regex |
|:-------|:------|
| gameId | \d+   |

---

## meta_game
**URL Template**
`https://api-web.nhle.com/v1/meta/game/{gameId}`

**Path Parameters**
| Name   | Regex |
|:-------|:------|
| gameId | \d+   |

---

## score
**URL Template**
`https://api-web.nhle.com/v1/score/{date}`

**Path Parameters**
| Name | Regex                      |
|:-----|:---------------------------|
| date | [0-9]{4}-[0-9]{2}-[0-9]{2} |

---

## score_now
**URL Template**
`https://api-web.nhle.com/v1/score/now`

---

## scoreboard
**URL Template**
`https://api-web.nhle.com/v1/scoreboard/{date}`

**Path Parameters**
| Name | Regex                      |
|:-----|:---------------------------|
| date | [0-9]{4}-[0-9]{2}-[0-9]{2} |

---

## scoreboard_now
**URL Template**
`https://api-web.nhle.com/v1/scoreboard/now`

---

## wsc_game_story
**URL Template**
`https://api-web.nhle.com/v1/wsc/game-story/{gameId}`

**Path Parameters**
| Name   | Regex |
|:-------|:------|
| gameId | \d+   |

---

## wsc_play_by_play
**URL Template**
`https://api-web.nhle.com/v1/wsc/play-by-play/{gameId}`

**Path Parameters**
| Name   | Regex |
|:-------|:------|
| gameId | \d+   |

---

## partner_game_now
**URL Template**
`https://api-web.nhle.com/v1/partner-game/{countryCode}/now`

**Path Parameters**
| Name        | Regex |
|:------------|:------|
| countryCode | NA    |

---

# Event

## ppt_replay
**URL Template**
`https://api-web.nhle.com/v1/ppt-replay/{gameId}/{eventNumber}`

**Path Parameters**
| Name        | Regex |
|:------------|:------|
| gameId      | NA    |
| eventNumber | NA    |

---

## ppt_replay_goal
**URL Template**
`https://api-web.nhle.com/v1/ppt-replay/goal/{gameId}/{eventNumber}`

**Path Parameters**
| Name        | Regex |
|:------------|:------|
| gameId      | NA    |
| eventNumber | NA    |

---

# Playoff

## meta_playoff_series
**URL Template**
`https://api-web.nhle.com/v1/meta/playoff-series/{year}/{seriesLetter}`

**Path Parameters**
| Name         | Regex |
|:-------------|:------|
| year         | NA    |
| seriesLetter | NA    |

---

## playoff_bracket
**URL Template**
`https://api-web.nhle.com/v1/playoff-bracket/{year}`

**Path Parameters**
| Name | Regex    |
|:-----|:---------|
| year | [0-9]{4} |

---

## playoff_series_carousel
**URL Template**
`https://api-web.nhle.com/v1/playoff-series/carousel/{season}`

**Path Parameters**
| Name   | Regex    |
|:-------|:---------|
| season | [0-9]{8} |

---

## schedule_playoff_series
**URL Template**
`https://api-web.nhle.com/v1/schedule/playoff-series/{season}/{seriesLetter}`

**Path Parameters**
| Name         | Regex    |
|:-------------|:---------|
| season       | [0-9]{8} |
| seriesLetter | \w       |

---

# Draft

## draft_picks
**URL Template**
`https://api-web.nhle.com/v1/draft/picks/{year}/{round}`

**Path Parameters**
| Name  | Regex      |
|:------|:-----------|
| year  | [0-9]{4}   |
| round | [0-9]{1,2} |

---

## draft_picks_all
**URL Template**
`https://api-web.nhle.com/v1/draft/picks/{year}/all`

**Path Parameters**
| Name | Regex    |
|:-----|:---------|
| year | [0-9]{4} |

---

## draft_picks_now
**URL Template**
`https://api-web.nhle.com/v1/draft/picks/now`

---

## draft_rankings
**URL Template**
`https://api-web.nhle.com/v1/draft/rankings/{year}/{rankingCategory}`

**Path Parameters**
| Name            | Regex |
|:----------------|:------|
| year            | NA    |
| rankingCategory | NA    |

---

## draft_rankings_now
**URL Template**
`https://api-web.nhle.com/v1/draft/rankings/now`

---

## draft_tracker_picks_now
**URL Template**
`https://api-web.nhle.com/v1/draft-tracker/picks/now`

---

# Other

## location
**URL Template**
`https://api-web.nhle.com/v1/location`

---

## network_tv_schedule
**URL Template**
`https://api-web.nhle.com/v1/network/tv-schedule/{date}`

**Path Parameters**
| Name | Regex                      |
|:-----|:---------------------------|
| date | [0-9]{4}-[0-9]{2}-[0-9]{2} |

---

## network_tv_schedule_now
**URL Template**
`https://api-web.nhle.com/v1/network/tv-schedule/now`

---

## partner_game_now
**URL Template**
`https://api-web.nhle.com/v1/partner-game/{countryCode}/now`

**Path Parameters**
| Name        | Regex |
|:------------|:------|
| countryCode | NA    |

---

## postal_lookup
**URL Template**
`https://api-web.nhle.com/v1/postal-lookup/{postalCode}`

**Path Parameters**
| Name       | Regex |
|:-----------|:------|
| postalCode | NA    |

---

## smartlinks
**URL Template**
`https://api-web.nhle.com/v1/smartlinks`

**Query Parameters**
| Name   | Type   |
|:-------|:-------|
| handle | string |

---

## where_to_watch
**URL Template**
`https://api-web.nhle.com/v1/where-to-watch`

**Query Parameters**
| Name    | Type   |
|:--------|:-------|
| include | string |