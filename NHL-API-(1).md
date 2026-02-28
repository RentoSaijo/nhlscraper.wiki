# League

## schedule
**Base URL:** `https://api-web.nhle.com/`

**Path template:** `v1/schedule/{date}`

**URL template:** `https://api-web.nhle.com/v1/schedule/{date}`

**Path parameters:**
|name |regex                      |
|:----|:--------------------------|
|date |[0-9]{4}-[0-9]{2}-[0-9]{2} |

**Query parameters (documented):** (none)

---

## schedule_now
**Base URL:** `https://api-web.nhle.com/`

**Path template:** `v1/schedule/now`

**URL template:** `https://api-web.nhle.com/v1/schedule/now`

**Path parameters:** (none)

**Query parameters (documented):** (none)

---

## schedule_calendar
**Base URL:** `https://api-web.nhle.com/`

**Path template:** `v1/schedule-calendar/{date}`

**URL template:** `https://api-web.nhle.com/v1/schedule-calendar/{date}`

**Path parameters:**
|name |regex                      |
|:----|:--------------------------|
|date |[0-9]{4}-[0-9]{2}-[0-9]{2} |

**Query parameters (documented):** (none)

---

## schedule_calendar_now
**Base URL:** `https://api-web.nhle.com/`

**Path template:** `v1/schedule-calendar/now`

**URL template:** `https://api-web.nhle.com/v1/schedule-calendar/now`

**Path parameters:** (none)

**Query parameters (documented):** (none)

---

## season
**Base URL:** `https://api-web.nhle.com/`

**Path template:** `v1/season`

**URL template:** `https://api-web.nhle.com/v1/season`

**Path parameters:** (none)

**Query parameters (documented):** (none)

---

## standings
**Base URL:** `https://api-web.nhle.com/`

**Path template:** `v1/standings/{date}`

**URL template:** `https://api-web.nhle.com/v1/standings/{date}`

**Path parameters:**
|name |regex                      |
|:----|:--------------------------|
|date |[0-9]{4}-[0-9]{2}-[0-9]{2} |

**Query parameters (documented):** (none)

---

## standings_now
**Base URL:** `https://api-web.nhle.com/`

**Path template:** `v1/standings/now`

**URL template:** `https://api-web.nhle.com/v1/standings/now`

**Path parameters:** (none)

**Query parameters (documented):** (none)

---

## standings_season
**Base URL:** `https://api-web.nhle.com/`

**Path template:** `v1/standings-season`

**URL template:** `https://api-web.nhle.com/v1/standings-season`

**Path parameters:** (none)

**Query parameters (documented):** (none)

---

# Team

## club_schedule_month
**Base URL:** `https://api-web.nhle.com/`

**Path template:** `v1/club-schedule/{team}/month/{month}`

**URL template:** `https://api-web.nhle.com/v1/club-schedule/{team}/month/{month}`

**Path parameters:**
|name  |regex             |
|:-----|:-----------------|
|team  |\w{3}             |
|month |[0-9]{4}-[0-9]{2} |

**Query parameters (documented):** (none)

---

## club_schedule_month_now
**Base URL:** `https://api-web.nhle.com/`

**Path template:** `v1/club-schedule/{team}/month/now`

**URL template:** `https://api-web.nhle.com/v1/club-schedule/{team}/month/now`

**Path parameters:**
|name |regex |
|:----|:-----|
|team |\w{3} |

**Query parameters (documented):** (none)

---

## club_schedule_season
**Base URL:** `https://api-web.nhle.com/`

**Path template:** `v1/club-schedule-season/{team}/{season}`

**URL template:** `https://api-web.nhle.com/v1/club-schedule-season/{team}/{season}`

**Path parameters:**
|name   |regex    |
|:------|:--------|
|team   |\w{3}    |
|season |[0-9]{8} |

**Query parameters (documented):** (none)

---

## club_schedule_season_now
**Base URL:** `https://api-web.nhle.com/`

**Path template:** `v1/club-schedule-season/{team}/now`

**URL template:** `https://api-web.nhle.com/v1/club-schedule-season/{team}/now`

**Path parameters:**
|name |regex |
|:----|:-----|
|team |\w{3} |

**Query parameters (documented):** (none)

---

## club_schedule_week
**Base URL:** `https://api-web.nhle.com/`

**Path template:** `v1/club-schedule/{team}/week/{date}`

**URL template:** `https://api-web.nhle.com/v1/club-schedule/{team}/week/{date}`

**Path parameters:**
|name |regex                      |
|:----|:--------------------------|
|team |\w{3}                      |
|date |[0-9]{4}-[0-9]{2}-[0-9]{2} |

**Query parameters (documented):** (none)

---

## club_schedule_week_now
**Base URL:** `https://api-web.nhle.com/`

**Path template:** `v1/club-schedule/{team}/week/now`

**URL template:** `https://api-web.nhle.com/v1/club-schedule/{team}/week/now`

**Path parameters:**
|name |regex |
|:----|:-----|
|team |\w{3} |

**Query parameters (documented):** (none)

---

## club_stats
**Base URL:** `https://api-web.nhle.com/`

**Path template:** `v1/club-stats/{team}/{season}/{gameType}`

**URL template:** `https://api-web.nhle.com/v1/club-stats/{team}/{season}/{gameType}`

**Path parameters:**
|name     |regex      |
|:--------|:----------|
|team     |\w{3}      |
|season   |[0-9]{8}   |
|gameType |[0-9]{1,2} |

**Query parameters (documented):** (none)

---

## club_stats_now
**Base URL:** `https://api-web.nhle.com/`

**Path template:** `v1/club-stats/{team}/now`

**URL template:** `https://api-web.nhle.com/v1/club-stats/{team}/now`

**Path parameters:**
|name |regex |
|:----|:-----|
|team |\w{3} |

**Query parameters (documented):** (none)

---

## club_stats_season
**Base URL:** `https://api-web.nhle.com/`

**Path template:** `v1/club-stats-season/{team}`

**URL template:** `https://api-web.nhle.com/v1/club-stats-season/{team}`

**Path parameters:**
|name |regex |
|:----|:-----|
|team |\w{3} |

**Query parameters (documented):** (none)

---

## edge_team_detail
**Base URL:** `https://api-web.nhle.com/`

**Path template:** `v1/edge/team-detail/{teamId}/{season}/{gameType}`

**URL template:** `https://api-web.nhle.com/v1/edge/team-detail/{teamId}/{season}/{gameType}`

**Path parameters:**
|name     |regex      |
|:--------|:----------|
|teamId   |NA         |
|season   |[0-9]{8}   |
|gameType |[0-9]{1,2} |

**Query parameters (documented):** (none)

---

## edge_team_detail_now
**Base URL:** `https://api-web.nhle.com/`

**Path template:** `v1/edge/team-detail/{teamId}/now`

**URL template:** `https://api-web.nhle.com/v1/edge/team-detail/{teamId}/now`

**Path parameters:**
|name   |regex |
|:------|:-----|
|teamId |NA    |

**Query parameters (documented):** (none)

---

## edge_team_landing
**Base URL:** `https://api-web.nhle.com/`

**Path template:** `v1/edge/team-landing/{season}/{gameType}`

**URL template:** `https://api-web.nhle.com/v1/edge/team-landing/{season}/{gameType}`

**Path parameters:**
|name     |regex      |
|:--------|:----------|
|season   |[0-9]{8}   |
|gameType |[0-9]{1,2} |

**Query parameters (documented):** (none)

---

## edge_team_landing_now
**Base URL:** `https://api-web.nhle.com/`

**Path template:** `v1/edge/team-landing/now`

**URL template:** `https://api-web.nhle.com/v1/edge/team-landing/now`

**Path parameters:** (none)

**Query parameters (documented):** (none)

---

## edge_team_shot_location_detail
**Base URL:** `https://api-web.nhle.com/`

**Path template:** `v1/edge/team-shot-location-detail/{teamId}/{season}/{gameType}`

**URL template:** `https://api-web.nhle.com/v1/edge/team-shot-location-detail/{teamId}/{season}/{gameType}`

**Path parameters:**
|name     |regex      |
|:--------|:----------|
|teamId   |NA         |
|season   |[0-9]{8}   |
|gameType |[0-9]{1,2} |

**Query parameters (documented):** (none)

---

## edge_team_shot_location_detail_now
**Base URL:** `https://api-web.nhle.com/`

**Path template:** `v1/edge/team-shot-location-detail/{teamId}/now`

**URL template:** `https://api-web.nhle.com/v1/edge/team-shot-location-detail/{teamId}/now`

**Path parameters:**
|name   |regex |
|:------|:-----|
|teamId |NA    |

**Query parameters (documented):** (none)

---

## edge_team_shot_location_top_10
**Base URL:** `https://api-web.nhle.com/`

**Path template:** `v1/edge/team-shot-location-top-10/{position}/{category}/{sortBy}/{season}/{gameType}`

**URL template:** `https://api-web.nhle.com/v1/edge/team-shot-location-top-10/{position}/{category}/{sortBy}/{season}/{gameType}`

**Path parameters:**
|name     |regex      |
|:--------|:----------|
|position |NA         |
|category |NA         |
|sortBy   |NA         |
|season   |[0-9]{8}   |
|gameType |[0-9]{1,2} |

**Query parameters (documented):** (none)

---

## edge_team_shot_location_top_10_now
**Base URL:** `https://api-web.nhle.com/`

**Path template:** `v1/edge/team-shot-location-top-10/{position}/{category}/{sortBy}/now`

**URL template:** `https://api-web.nhle.com/v1/edge/team-shot-location-top-10/{position}/{category}/{sortBy}/now`

**Path parameters:**
|name     |regex |
|:--------|:-----|
|position |NA    |
|category |NA    |
|sortBy   |NA    |

**Query parameters (documented):** (none)

---

## edge_team_shot_speed_detail
**Base URL:** `https://api-web.nhle.com/`

**Path template:** `v1/edge/team-shot-speed-detail/{teamId}/{season}/{gameType}`

**URL template:** `https://api-web.nhle.com/v1/edge/team-shot-speed-detail/{teamId}/{season}/{gameType}`

**Path parameters:**
|name     |regex      |
|:--------|:----------|
|teamId   |NA         |
|season   |[0-9]{8}   |
|gameType |[0-9]{1,2} |

**Query parameters (documented):** (none)

---

## edge_team_shot_speed_detail_now
**Base URL:** `https://api-web.nhle.com/`

**Path template:** `v1/edge/team-shot-speed-detail/{teamId}/now`

**URL template:** `https://api-web.nhle.com/v1/edge/team-shot-speed-detail/{teamId}/now`

**Path parameters:**
|name   |regex |
|:------|:-----|
|teamId |NA    |

**Query parameters (documented):** (none)

---

## edge_team_skating_distance_detail
**Base URL:** `https://api-web.nhle.com/`

**Path template:** `v1/edge/team-skating-distance-detail/{teamId}/{season}/{gameType}`

**URL template:** `https://api-web.nhle.com/v1/edge/team-skating-distance-detail/{teamId}/{season}/{gameType}`

**Path parameters:**
|name     |regex      |
|:--------|:----------|
|teamId   |NA         |
|season   |[0-9]{8}   |
|gameType |[0-9]{1,2} |

**Query parameters (documented):** (none)

---

## edge_team_skating_distance_detail_now
**Base URL:** `https://api-web.nhle.com/`

**Path template:** `v1/edge/team-skating-distance-detail/{teamId}/now`

**URL template:** `https://api-web.nhle.com/v1/edge/team-skating-distance-detail/{teamId}/now`

**Path parameters:**
|name   |regex |
|:------|:-----|
|teamId |NA    |

**Query parameters (documented):** (none)

---

## edge_team_skating_distance_top_10
**Base URL:** `https://api-web.nhle.com/`

**Path template:** `v1/edge/team-skating-distance-top-10/{positions}/{strength}/{sortBy}/{season}/{gameType}`

**URL template:** `https://api-web.nhle.com/v1/edge/team-skating-distance-top-10/{positions}/{strength}/{sortBy}/{season}/{gameType}`

**Path parameters:**
|name      |regex      |
|:---------|:----------|
|positions |NA         |
|strength  |NA         |
|sortBy    |NA         |
|season    |[0-9]{8}   |
|gameType  |[0-9]{1,2} |

**Query parameters (documented):** (none)

---

## edge_team_skating_distance_top_10_now
**Base URL:** `https://api-web.nhle.com/`

**Path template:** `v1/edge/team-skating-distance-top-10/{positions}/{strength}/{sortBy}/now`

**URL template:** `https://api-web.nhle.com/v1/edge/team-skating-distance-top-10/{positions}/{strength}/{sortBy}/now`

**Path parameters:**
|name      |regex |
|:---------|:-----|
|positions |NA    |
|strength  |NA    |
|sortBy    |NA    |

**Query parameters (documented):** (none)

---

## edge_team_skating_speed_detail
**Base URL:** `https://api-web.nhle.com/`

**Path template:** `v1/edge/team-skating-speed-detail/{teamId}/{season}/{gameType}`

**URL template:** `https://api-web.nhle.com/v1/edge/team-skating-speed-detail/{teamId}/{season}/{gameType}`

**Path parameters:**
|name     |regex      |
|:--------|:----------|
|teamId   |NA         |
|season   |[0-9]{8}   |
|gameType |[0-9]{1,2} |

**Query parameters (documented):** (none)

---

## edge_team_skating_speed_detail_now
**Base URL:** `https://api-web.nhle.com/`

**Path template:** `v1/edge/team-skating-speed-detail/{teamId}/now`

**URL template:** `https://api-web.nhle.com/v1/edge/team-skating-speed-detail/{teamId}/now`

**Path parameters:**
|name   |regex |
|:------|:-----|
|teamId |NA    |

**Query parameters (documented):** (none)

---

## edge_team_skating_speed_top_10
**Base URL:** `https://api-web.nhle.com/`

**Path template:** `v1/edge/team-skating-speed-top-10/{positions}/{sortBy}/{season}/{gameType}`

**URL template:** `https://api-web.nhle.com/v1/edge/team-skating-speed-top-10/{positions}/{sortBy}/{season}/{gameType}`

**Path parameters:**
|name      |regex      |
|:---------|:----------|
|positions |NA         |
|sortBy    |NA         |
|season    |[0-9]{8}   |
|gameType  |[0-9]{1,2} |

**Query parameters (documented):** (none)

---

## edge_team_skating_speed_top_10_now
**Base URL:** `https://api-web.nhle.com/`

**Path template:** `v1/edge/team-skating-speed-top-10/{positions}/{sortBy}/now`

**URL template:** `https://api-web.nhle.com/v1/edge/team-skating-speed-top-10/{positions}/{sortBy}/now`

**Path parameters:**
|name      |regex |
|:---------|:-----|
|positions |NA    |
|sortBy    |NA    |

**Query parameters (documented):** (none)

---

## edge_team_zone_time_details
**Base URL:** `https://api-web.nhle.com/`

**Path template:** `v1/edge/team-zone-time-details/{teamId}/{season}/{gameType}`

**URL template:** `https://api-web.nhle.com/v1/edge/team-zone-time-details/{teamId}/{season}/{gameType}`

**Path parameters:**
|name     |regex      |
|:--------|:----------|
|teamId   |NA         |
|season   |[0-9]{8}   |
|gameType |[0-9]{1,2} |

**Query parameters (documented):** (none)

---

## edge_team_zone_time_details_now
**Base URL:** `https://api-web.nhle.com/`

**Path template:** `v1/edge/team-zone-time-details/{teamId}/now`

**URL template:** `https://api-web.nhle.com/v1/edge/team-zone-time-details/{teamId}/now`

**Path parameters:**
|name   |regex |
|:------|:-----|
|teamId |NA    |

**Query parameters (documented):** (none)

---

## edge_team_zone_time_top_10
**Base URL:** `https://api-web.nhle.com/`

**Path template:** `v1/edge/team-zone-time-top-10/{strength}/{sortBy}/{season}/{gameType}`

**URL template:** `https://api-web.nhle.com/v1/edge/team-zone-time-top-10/{strength}/{sortBy}/{season}/{gameType}`

**Path parameters:**
|name     |regex      |
|:--------|:----------|
|strength |NA         |
|sortBy   |NA         |
|season   |[0-9]{8}   |
|gameType |[0-9]{1,2} |

**Query parameters (documented):** (none)

---

## edge_team_zone_time_top_10_now
**Base URL:** `https://api-web.nhle.com/`

**Path template:** `v1/edge/team-zone-time-top-10/{strength}/{sortBy}/now`

**URL template:** `https://api-web.nhle.com/v1/edge/team-zone-time-top-10/{strength}/{sortBy}/now`

**Path parameters:**
|name     |regex |
|:--------|:-----|
|strength |NA    |
|sortBy   |NA    |

**Query parameters (documented):** (none)

---

## roster
**Base URL:** `https://api-web.nhle.com/`

**Path template:** `v1/roster/{team}/{season}`

**URL template:** `https://api-web.nhle.com/v1/roster/{team}/{season}`

**Path parameters:**
|name   |regex    |
|:------|:--------|
|team   |\w{3}    |
|season |[0-9]{8} |

**Query parameters (documented):** (none)

---

## roster_current
**Base URL:** `https://api-web.nhle.com/`

**Path template:** `v1/roster/{team}/current`

**URL template:** `https://api-web.nhle.com/v1/roster/{team}/current`

**Path parameters:**
|name |regex |
|:----|:-----|
|team |\w{3} |

**Query parameters (documented):** (none)

---

## roster_season
**Base URL:** `https://api-web.nhle.com/`

**Path template:** `v1/roster-season/{team}`

**URL template:** `https://api-web.nhle.com/v1/roster-season/{team}`

**Path parameters:**
|name |regex |
|:----|:-----|
|team |\w{3} |

**Query parameters (documented):** (none)

---

## prospects
**Base URL:** `https://api-web.nhle.com/`

**Path template:** `v1/prospects/{team}`

**URL template:** `https://api-web.nhle.com/v1/prospects/{team}`

**Path parameters:**
|name |regex |
|:----|:-----|
|team |\w{3} |

**Query parameters (documented):** (none)

---

## scoreboard_team_now
**Base URL:** `https://api-web.nhle.com/`

**Path template:** `v1/scoreboard/{team}/now`

**URL template:** `https://api-web.nhle.com/v1/scoreboard/{team}/now`

**Path parameters:**
|name |regex |
|:----|:-----|
|team |\w{3} |

**Query parameters (documented):** (none)

---

# Player

## player_game_log
**Base URL:** `https://api-web.nhle.com/`

**Path template:** `v1/player/{playerId}/game-log/{season}/{gameType}`

**URL template:** `https://api-web.nhle.com/v1/player/{playerId}/game-log/{season}/{gameType}`

**Path parameters:**
|name     |regex      |
|:--------|:----------|
|playerId |NA         |
|season   |[0-9]{8}   |
|gameType |[0-9]{1,2} |

**Query parameters (documented):** (none)

---

## player_game_log_now
**Base URL:** `https://api-web.nhle.com/`

**Path template:** `v1/player/{playerId}/game-log/now`

**URL template:** `https://api-web.nhle.com/v1/player/{playerId}/game-log/now`

**Path parameters:**
|name     |regex |
|:--------|:-----|
|playerId |NA    |

**Query parameters (documented):** (none)

---

## player_landing
**Base URL:** `https://api-web.nhle.com/`

**Path template:** `v1/player/{playerId}/landing`

**URL template:** `https://api-web.nhle.com/v1/player/{playerId}/landing`

**Path parameters:**
|name     |regex |
|:--------|:-----|
|playerId |NA    |

**Query parameters (documented):** (none)

---

## player_spotlight
**Base URL:** `https://api-web.nhle.com/`

**Path template:** `v1/player-spotlight`

**URL template:** `https://api-web.nhle.com/v1/player-spotlight`

**Path parameters:** (none)

**Query parameters (documented):** (none)

---

# Skater

## cat_edge_skater_detail
**Base URL:** `https://api-web.nhle.com/`

**Path template:** `v1/cat/edge/skater-detail/{playerId}/{season}/{gameType}`

**URL template:** `https://api-web.nhle.com/v1/cat/edge/skater-detail/{playerId}/{season}/{gameType}`

**Path parameters:**
|name     |regex      |
|:--------|:----------|
|playerId |NA         |
|season   |[0-9]{8}   |
|gameType |[0-9]{1,2} |

**Query parameters (documented):** (none)

---

## cat_edge_skater_detail_now
**Base URL:** `https://api-web.nhle.com/`

**Path template:** `v1/cat/edge/skater-detail/{playerId}/now`

**URL template:** `https://api-web.nhle.com/v1/cat/edge/skater-detail/{playerId}/now`

**Path parameters:**
|name     |regex |
|:--------|:-----|
|playerId |NA    |

**Query parameters (documented):** (none)

---

## edge_skater_comparison
**Base URL:** `https://api-web.nhle.com/`

**Path template:** `v1/edge/skater-comparison/{playerId}/{season}/{gameType}`

**URL template:** `https://api-web.nhle.com/v1/edge/skater-comparison/{playerId}/{season}/{gameType}`

**Path parameters:**
|name     |regex |
|:--------|:-----|
|playerId |NA    |
|season   |NA    |
|gameType |NA    |

**Query parameters (documented):** (none)

---

## edge_skater_comparison_now
**Base URL:** `https://api-web.nhle.com/`

**Path template:** `v1/edge/skater-comparison/{playerId}/now`

**URL template:** `https://api-web.nhle.com/v1/edge/skater-comparison/{playerId}/now`

**Path parameters:**
|name     |regex |
|:--------|:-----|
|playerId |NA    |

**Query parameters (documented):** (none)

---

## edge_skater_detail
**Base URL:** `https://api-web.nhle.com/`

**Path template:** `v1/edge/skater-detail/{playerId}/{season}/{gameType}`

**URL template:** `https://api-web.nhle.com/v1/edge/skater-detail/{playerId}/{season}/{gameType}`

**Path parameters:**
|name     |regex      |
|:--------|:----------|
|playerId |NA         |
|season   |[0-9]{8}   |
|gameType |[0-9]{1,2} |

**Query parameters (documented):** (none)

---

## edge_skater_detail_now
**Base URL:** `https://api-web.nhle.com/`

**Path template:** `v1/edge/skater-detail/{playerId}/now`

**URL template:** `https://api-web.nhle.com/v1/edge/skater-detail/{playerId}/now`

**Path parameters:**
|name     |regex |
|:--------|:-----|
|playerId |NA    |

**Query parameters (documented):** (none)

---

## edge_skater_distance_top_10
**Base URL:** `https://api-web.nhle.com/`

**Path template:** `v1/edge/skater-distance-top-10/{positions}/{strength}/{sortBy}/{season}/{gameType}`

**URL template:** `https://api-web.nhle.com/v1/edge/skater-distance-top-10/{positions}/{strength}/{sortBy}/{season}/{gameType}`

**Path parameters:**
|name      |regex      |
|:---------|:----------|
|positions |NA         |
|strength  |NA         |
|sortBy    |NA         |
|season    |[0-9]{8}   |
|gameType  |[0-9]{1,2} |

**Query parameters (documented):** (none)

---

## edge_skater_distance_top_10_now
**Base URL:** `https://api-web.nhle.com/`

**Path template:** `v1/edge/skater-distance-top-10/{positions}/{strength}/{sortBy}/now`

**URL template:** `https://api-web.nhle.com/v1/edge/skater-distance-top-10/{positions}/{strength}/{sortBy}/now`

**Path parameters:**
|name      |regex |
|:---------|:-----|
|positions |NA    |
|strength  |NA    |
|sortBy    |NA    |

**Query parameters (documented):** (none)

---

## edge_skater_landing
**Base URL:** `https://api-web.nhle.com/`

**Path template:** `v1/edge/skater-landing/{season}/{gameType}`

**URL template:** `https://api-web.nhle.com/v1/edge/skater-landing/{season}/{gameType}`

**Path parameters:**
|name     |regex |
|:--------|:-----|
|season   |NA    |
|gameType |NA    |

**Query parameters (documented):** (none)

---

## edge_skater_landing_now
**Base URL:** `https://api-web.nhle.com/`

**Path template:** `v1/edge/skater-landing/now`

**URL template:** `https://api-web.nhle.com/v1/edge/skater-landing/now`

**Path parameters:** (none)

**Query parameters (documented):** (none)

---

## edge_skater_shot_location_detail
**Base URL:** `https://api-web.nhle.com/`

**Path template:** `v1/edge/skater-shot-location-detail/{playerId}/{season}/{gameType}`

**URL template:** `https://api-web.nhle.com/v1/edge/skater-shot-location-detail/{playerId}/{season}/{gameType}`

**Path parameters:**
|name     |regex      |
|:--------|:----------|
|playerId |NA         |
|season   |[0-9]{8}   |
|gameType |[0-9]{1,2} |

**Query parameters (documented):** (none)

---

## edge_skater_shot_location_detail_now
**Base URL:** `https://api-web.nhle.com/`

**Path template:** `v1/edge/skater-shot-location-detail/{playerId}/now`

**URL template:** `https://api-web.nhle.com/v1/edge/skater-shot-location-detail/{playerId}/now`

**Path parameters:**
|name     |regex |
|:--------|:-----|
|playerId |NA    |

**Query parameters (documented):** (none)

---

## edge_skater_shot_location_top_10
**Base URL:** `https://api-web.nhle.com/`

**Path template:** `v1/edge/skater-shot-location-top-10/{position}/{category}/{sortBy}/{season}/{gameType}`

**URL template:** `https://api-web.nhle.com/v1/edge/skater-shot-location-top-10/{position}/{category}/{sortBy}/{season}/{gameType}`

**Path parameters:**
|name     |regex      |
|:--------|:----------|
|position |NA         |
|category |NA         |
|sortBy   |NA         |
|season   |[0-9]{8}   |
|gameType |[0-9]{1,2} |

**Query parameters (documented):** (none)

---

## edge_skater_shot_location_top_10_now
**Base URL:** `https://api-web.nhle.com/`

**Path template:** `v1/edge/skater-shot-location-top-10/{position}/{category}/{sortBy}/now`

**URL template:** `https://api-web.nhle.com/v1/edge/skater-shot-location-top-10/{position}/{category}/{sortBy}/now`

**Path parameters:**
|name     |regex |
|:--------|:-----|
|position |NA    |
|category |NA    |
|sortBy   |NA    |

**Query parameters (documented):** (none)

---

## edge_skater_shot_speed_detail
**Base URL:** `https://api-web.nhle.com/`

**Path template:** `v1/edge/skater-shot-speed-detail/{playerId}/{season}/{gameType}`

**URL template:** `https://api-web.nhle.com/v1/edge/skater-shot-speed-detail/{playerId}/{season}/{gameType}`

**Path parameters:**
|name     |regex      |
|:--------|:----------|
|playerId |NA         |
|season   |[0-9]{8}   |
|gameType |[0-9]{1,2} |

**Query parameters (documented):** (none)

---

## edge_skater_shot_speed_detail_now
**Base URL:** `https://api-web.nhle.com/`

**Path template:** `v1/edge/skater-shot-speed-detail/{playerId}/now`

**URL template:** `https://api-web.nhle.com/v1/edge/skater-shot-speed-detail/{playerId}/now`

**Path parameters:**
|name     |regex |
|:--------|:-----|
|playerId |NA    |

**Query parameters (documented):** (none)

---

## edge_skater_shot_speed_top_10
**Base URL:** `https://api-web.nhle.com/`

**Path template:** `v1/edge/skater-shot-speed-top-10/{positions}/{sortBy}/{season}/{gameType}`

**URL template:** `https://api-web.nhle.com/v1/edge/skater-shot-speed-top-10/{positions}/{sortBy}/{season}/{gameType}`

**Path parameters:**
|name      |regex      |
|:---------|:----------|
|positions |NA         |
|sortBy    |NA         |
|season    |[0-9]{8}   |
|gameType  |[0-9]{1,2} |

**Query parameters (documented):** (none)

---

## edge_skater_shot_speed_top_10_now
**Base URL:** `https://api-web.nhle.com/`

**Path template:** `v1/edge/skater-shot-speed-top-10/{positions}/{sortBy}/now`

**URL template:** `https://api-web.nhle.com/v1/edge/skater-shot-speed-top-10/{positions}/{sortBy}/now`

**Path parameters:**
|name      |regex |
|:---------|:-----|
|positions |NA    |
|sortBy    |NA    |

**Query parameters (documented):** (none)

---

## edge_skater_skating_distance_detail
**Base URL:** `https://api-web.nhle.com/`

**Path template:** `v1/edge/skater-skating-distance-detail/{playerId}/{season}/{gameType}`

**URL template:** `https://api-web.nhle.com/v1/edge/skater-skating-distance-detail/{playerId}/{season}/{gameType}`

**Path parameters:**
|name     |regex      |
|:--------|:----------|
|playerId |NA         |
|season   |[0-9]{8}   |
|gameType |[0-9]{1,2} |

**Query parameters (documented):** (none)

---

## edge_skater_skating_distance_detail_now
**Base URL:** `https://api-web.nhle.com/`

**Path template:** `v1/edge/skater-skating-distance-detail/{playerId}/now`

**URL template:** `https://api-web.nhle.com/v1/edge/skater-skating-distance-detail/{playerId}/now`

**Path parameters:**
|name     |regex |
|:--------|:-----|
|playerId |NA    |

**Query parameters (documented):** (none)

---

## edge_skater_skating_speed_detail
**Base URL:** `https://api-web.nhle.com/`

**Path template:** `v1/edge/skater-skating-speed-detail/{playerId}/{season}/{gameType}`

**URL template:** `https://api-web.nhle.com/v1/edge/skater-skating-speed-detail/{playerId}/{season}/{gameType}`

**Path parameters:**
|name     |regex      |
|:--------|:----------|
|playerId |NA         |
|season   |[0-9]{8}   |
|gameType |[0-9]{1,2} |

**Query parameters (documented):** (none)

---

## edge_skater_skating_speed_detail_now
**Base URL:** `https://api-web.nhle.com/`

**Path template:** `v1/edge/skater-skating-speed-detail/{playerId}/now`

**URL template:** `https://api-web.nhle.com/v1/edge/skater-skating-speed-detail/{playerId}/now`

**Path parameters:**
|name     |regex |
|:--------|:-----|
|playerId |NA    |

**Query parameters (documented):** (none)

---

## edge_skater_speed_top_10
**Base URL:** `https://api-web.nhle.com/`

**Path template:** `v1/edge/skater-speed-top-10/{positions}/{sortBy}/{season}/{gameType}`

**URL template:** `https://api-web.nhle.com/v1/edge/skater-speed-top-10/{positions}/{sortBy}/{season}/{gameType}`

**Path parameters:**
|name      |regex      |
|:---------|:----------|
|positions |NA         |
|sortBy    |NA         |
|season    |[0-9]{8}   |
|gameType  |[0-9]{1,2} |

**Query parameters (documented):** (none)

---

## edge_skater_speed_top_10_now
**Base URL:** `https://api-web.nhle.com/`

**Path template:** `v1/edge/skater-speed-top-10/{positions}/{sortBy}/now`

**URL template:** `https://api-web.nhle.com/v1/edge/skater-speed-top-10/{positions}/{sortBy}/now`

**Path parameters:**
|name      |regex |
|:---------|:-----|
|positions |NA    |
|sortBy    |NA    |

**Query parameters (documented):** (none)

---

## edge_skater_zone_time
**Base URL:** `https://api-web.nhle.com/`

**Path template:** `v1/edge/skater-zone-time/{playerId}/{season}/{gameType}`

**URL template:** `https://api-web.nhle.com/v1/edge/skater-zone-time/{playerId}/{season}/{gameType}`

**Path parameters:**
|name     |regex      |
|:--------|:----------|
|playerId |NA         |
|season   |[0-9]{8}   |
|gameType |[0-9]{1,2} |

**Query parameters (documented):** (none)

---

## edge_skater_zone_time_now
**Base URL:** `https://api-web.nhle.com/`

**Path template:** `v1/edge/skater-zone-time/{playerId}/now`

**URL template:** `https://api-web.nhle.com/v1/edge/skater-zone-time/{playerId}/now`

**Path parameters:**
|name     |regex |
|:--------|:-----|
|playerId |NA    |

**Query parameters (documented):** (none)

---

## edge_skater_zone_time_top_10
**Base URL:** `https://api-web.nhle.com/`

**Path template:** `v1/edge/skater-zone-time-top-10/{positions}/{strength}/{sortBy}/{season}/{gameType}`

**URL template:** `https://api-web.nhle.com/v1/edge/skater-zone-time-top-10/{positions}/{strength}/{sortBy}/{season}/{gameType}`

**Path parameters:**
|name      |regex      |
|:---------|:----------|
|positions |NA         |
|strength  |NA         |
|sortBy    |NA         |
|season    |[0-9]{8}   |
|gameType  |[0-9]{1,2} |

**Query parameters (documented):** (none)

---

## edge_skater_zone_time_top_10_now
**Base URL:** `https://api-web.nhle.com/`

**Path template:** `v1/edge/skater-zone-time-top-10/{positions}/{strength}/{sortBy}/now`

**URL template:** `https://api-web.nhle.com/v1/edge/skater-zone-time-top-10/{positions}/{strength}/{sortBy}/now`

**Path parameters:**
|name      |regex |
|:---------|:-----|
|positions |NA    |
|strength  |NA    |
|sortBy    |NA    |

**Query parameters (documented):** (none)

---

## skater_stats_leaders
**Base URL:** `https://api-web.nhle.com/`

**Path template:** `v1/skater-stats-leaders/{season}/{gameType}`

**URL template:** `https://api-web.nhle.com/v1/skater-stats-leaders/{season}/{gameType}`

**Path parameters:**
|name     |regex      |
|:--------|:----------|
|season   |[0-9]{8}   |
|gameType |[0-9]{1,2} |

**Query parameters (documented):**
|name       |type   |
|:----------|:------|
|categories |string |
|limit      |int    |

---

## skater_stats_leaders_current
**Base URL:** `https://api-web.nhle.com/`

**Path template:** `v1/skater-stats-leaders/current`

**URL template:** `https://api-web.nhle.com/v1/skater-stats-leaders/current`

**Path parameters:** (none)

**Query parameters (documented):**
|name       |type   |
|:----------|:------|
|categories |string |
|limit      |int    |

---

# Goalie
## cat_edge_goalie_detail
**Base URL:** `https://api-web.nhle.com/`

**Path template:** `v1/cat/edge/goalie-detail/{playerId}/{season}/{gameType}`

**URL template:** `https://api-web.nhle.com/v1/cat/edge/goalie-detail/{playerId}/{season}/{gameType}`

**Path parameters:**
|name     |regex      |
|:--------|:----------|
|playerId |NA         |
|season   |[0-9]{8}   |
|gameType |[0-9]{1,2} |

**Query parameters (documented):** (none)

---

## cat_edge_goalie_detail_now
**Base URL:** `https://api-web.nhle.com/`

**Path template:** `v1/cat/edge/goalie-detail/{playerId}/now`

**URL template:** `https://api-web.nhle.com/v1/cat/edge/goalie-detail/{playerId}/now`

**Path parameters:**
|name     |regex |
|:--------|:-----|
|playerId |NA    |

**Query parameters (documented):** (none)

---

## edge_goalie_5v5_detail
**Base URL:** `https://api-web.nhle.com/`

**Path template:** `v1/edge/goalie-5v5-detail/{playerId}/{season}/{gameType}`

**URL template:** `https://api-web.nhle.com/v1/edge/goalie-5v5-detail/{playerId}/{season}/{gameType}`

**Path parameters:**
|name     |regex      |
|:--------|:----------|
|playerId |NA         |
|season   |[0-9]{8}   |
|gameType |[0-9]{1,2} |

**Query parameters (documented):** (none)

---

## edge_goalie_5v5_detail_now
**Base URL:** `https://api-web.nhle.com/`

**Path template:** `v1/edge/goalie-5v5-detail/{playerId}/now`

**URL template:** `https://api-web.nhle.com/v1/edge/goalie-5v5-detail/{playerId}/now`

**Path parameters:**
|name     |regex |
|:--------|:-----|
|playerId |NA    |

**Query parameters (documented):** (none)

---

## edge_goalie_5v5_top_10
**Base URL:** `https://api-web.nhle.com/`

**Path template:** `v1/edge/goalie-5v5-top-10/{sortBy}/{season}/{gameType}`

**URL template:** `https://api-web.nhle.com/v1/edge/goalie-5v5-top-10/{sortBy}/{season}/{gameType}`

**Path parameters:**
|name     |regex      |
|:--------|:----------|
|sortBy   |NA         |
|season   |[0-9]{8}   |
|gameType |[0-9]{1,2} |

**Query parameters (documented):** (none)

---

## edge_goalie_5v5_top_10_now
**Base URL:** `https://api-web.nhle.com/`

**Path template:** `v1/edge/goalie-5v5-top-10/{sortBy}/now`

**URL template:** `https://api-web.nhle.com/v1/edge/goalie-5v5-top-10/{sortBy}/now`

**Path parameters:**
|name   |regex |
|:------|:-----|
|sortBy |NA    |

**Query parameters (documented):** (none)

---

## edge_goalie_comparison
**Base URL:** `https://api-web.nhle.com/`

**Path template:** `v1/edge/goalie-comparison/{playerId}/{season}/{gameType}`

**URL template:** `https://api-web.nhle.com/v1/edge/goalie-comparison/{playerId}/{season}/{gameType}`

**Path parameters:**
|name     |regex      |
|:--------|:----------|
|playerId |NA         |
|season   |[0-9]{8}   |
|gameType |[0-9]{1,2} |

**Query parameters (documented):** (none)

---

## edge_goalie_comparison_now
**Base URL:** `https://api-web.nhle.com/`

**Path template:** `v1/edge/goalie-comparison/{playerId}/now`

**URL template:** `https://api-web.nhle.com/v1/edge/goalie-comparison/{playerId}/now`

**Path parameters:**
|name     |regex |
|:--------|:-----|
|playerId |NA    |

**Query parameters (documented):** (none)

---

## edge_goalie_detail
**Base URL:** `https://api-web.nhle.com/`

**Path template:** `v1/edge/goalie-detail/{playerId}/{season}/{gameType}`

**URL template:** `https://api-web.nhle.com/v1/edge/goalie-detail/{playerId}/{season}/{gameType}`

**Path parameters:**
|name     |regex      |
|:--------|:----------|
|playerId |NA         |
|season   |[0-9]{8}   |
|gameType |[0-9]{1,2} |

**Query parameters (documented):** (none)

---

## edge_goalie_detail_now
**Base URL:** `https://api-web.nhle.com/`

**Path template:** `v1/edge/goalie-detail/{playerId}/now`

**URL template:** `https://api-web.nhle.com/v1/edge/goalie-detail/{playerId}/now`

**Path parameters:**
|name     |regex |
|:--------|:-----|
|playerId |NA    |

**Query parameters (documented):** (none)

---

## edge_goalie_edge_save_pctg_top_10
**Base URL:** `https://api-web.nhle.com/`

**Path template:** `v1/edge/goalie-edge-save-pctg-top-10/{sortBy}/{season}/{gameType}`

**URL template:** `https://api-web.nhle.com/v1/edge/goalie-edge-save-pctg-top-10/{sortBy}/{season}/{gameType}`

**Path parameters:**
|name     |regex      |
|:--------|:----------|
|sortBy   |NA         |
|season   |[0-9]{8}   |
|gameType |[0-9]{1,2} |

**Query parameters (documented):** (none)

---

## edge_goalie_edge_save_pctg_top_10_now
**Base URL:** `https://api-web.nhle.com/`

**Path template:** `v1/edge/goalie-edge-save-pctg-top-10/{sortBy}/now`

**URL template:** `https://api-web.nhle.com/v1/edge/goalie-edge-save-pctg-top-10/{sortBy}/now`

**Path parameters:**
|name   |regex |
|:------|:-----|
|sortBy |NA    |

**Query parameters (documented):** (none)

---

## edge_goalie_landing
**Base URL:** `https://api-web.nhle.com/`

**Path template:** `v1/edge/goalie-landing/{season}/{gameType}`

**URL template:** `https://api-web.nhle.com/v1/edge/goalie-landing/{season}/{gameType}`

**Path parameters:**
|name     |regex |
|:--------|:-----|
|season   |NA    |
|gameType |NA    |

**Query parameters (documented):** (none)

---

## edge_goalie_landing_now
**Base URL:** `https://api-web.nhle.com/`

**Path template:** `v1/edge/goalie-landing/now`

**URL template:** `https://api-web.nhle.com/v1/edge/goalie-landing/now`

**Path parameters:** (none)

**Query parameters (documented):** (none)

---

## edge_goalie_save_percentage_detail
**Base URL:** `https://api-web.nhle.com/`

**Path template:** `v1/edge/goalie-save-percentage-detail/{playerId}/{season}/{gameType}`

**URL template:** `https://api-web.nhle.com/v1/edge/goalie-save-percentage-detail/{playerId}/{season}/{gameType}`

**Path parameters:**
|name     |regex      |
|:--------|:----------|
|playerId |NA         |
|season   |[0-9]{8}   |
|gameType |[0-9]{1,2} |

**Query parameters (documented):** (none)

---

## edge_goalie_save_percentage_detail_now
**Base URL:** `https://api-web.nhle.com/`

**Path template:** `v1/edge/goalie-save-percentage-detail/{playerId}/now`

**URL template:** `https://api-web.nhle.com/v1/edge/goalie-save-percentage-detail/{playerId}/now`

**Path parameters:**
|name     |regex |
|:--------|:-----|
|playerId |NA    |

**Query parameters (documented):** (none)

---

## edge_goalie_shot_location_detail
**Base URL:** `https://api-web.nhle.com/`

**Path template:** `v1/edge/goalie-shot-location-detail/{playerId}/{season}/{gameType}`

**URL template:** `https://api-web.nhle.com/v1/edge/goalie-shot-location-detail/{playerId}/{season}/{gameType}`

**Path parameters:**
|name     |regex      |
|:--------|:----------|
|playerId |NA         |
|season   |[0-9]{8}   |
|gameType |[0-9]{1,2} |

**Query parameters (documented):** (none)

---

## edge_goalie_shot_location_detail_now
**Base URL:** `https://api-web.nhle.com/`

**Path template:** `v1/edge/goalie-shot-location-detail/{playerId}/now`

**URL template:** `https://api-web.nhle.com/v1/edge/goalie-shot-location-detail/{playerId}/now`

**Path parameters:**
|name     |regex |
|:--------|:-----|
|playerId |NA    |

**Query parameters (documented):** (none)

---

## edge_goalie_shot_location_top_10
**Base URL:** `https://api-web.nhle.com/`

**Path template:** `v1/edge/goalie-shot-location-top-10/{category}/{sortBy}/{season}/{gameType}`

**URL template:** `https://api-web.nhle.com/v1/edge/goalie-shot-location-top-10/{category}/{sortBy}/{season}/{gameType}`

**Path parameters:**
|name     |regex      |
|:--------|:----------|
|category |NA         |
|sortBy   |NA         |
|season   |[0-9]{8}   |
|gameType |[0-9]{1,2} |

**Query parameters (documented):** (none)

---

## edge_goalie_shot_location_top_10_now
**Base URL:** `https://api-web.nhle.com/`

**Path template:** `v1/edge/goalie-shot-location-top-10/{category}/{sortBy}/now`

**URL template:** `https://api-web.nhle.com/v1/edge/goalie-shot-location-top-10/{category}/{sortBy}/now`

**Path parameters:**
|name     |regex |
|:--------|:-----|
|category |NA    |
|sortBy   |NA    |

**Query parameters (documented):** (none)

---

## goalie_stats_leaders
**Base URL:** `https://api-web.nhle.com/`

**Path template:** `v1/goalie-stats-leaders/{season}/{gameType}`

**URL template:** `https://api-web.nhle.com/v1/goalie-stats-leaders/{season}/{gameType}`

**Path parameters:**
|name     |regex      |
|:--------|:----------|
|season   |[0-9]{8}   |
|gameType |[0-9]{1,2} |

**Query parameters (documented):**
|name       |type   |
|:----------|:------|
|categories |string |
|limit      |int    |

---

## goalie_stats_leaders_current
**Base URL:** `https://api-web.nhle.com/`

**Path template:** `v1/goalie-stats-leaders/current`

**URL template:** `https://api-web.nhle.com/v1/goalie-stats-leaders/current`

**Path parameters:** (none)

**Query parameters (documented):**
|name       |type   |
|:----------|:------|
|categories |string |
|limit      |int    |

---

# Game

## gamecenter_boxscore
**Base URL:** `https://api-web.nhle.com/`

**Path template:** `v1/gamecenter/{gameId}/boxscore`

**URL template:** `https://api-web.nhle.com/v1/gamecenter/{gameId}/boxscore`

**Path parameters:**
|name   |regex |
|:------|:-----|
|gameId |\d+   |

**Query parameters (documented):** (none)

---

## gamecenter_landing
**Base URL:** `https://api-web.nhle.com/`

**Path template:** `v1/gamecenter/{gameId}/landing`

**URL template:** `https://api-web.nhle.com/v1/gamecenter/{gameId}/landing`

**Path parameters:**
|name   |regex |
|:------|:-----|
|gameId |\d+   |

**Query parameters (documented):** (none)

---

## gamecenter_play_by_play
**Base URL:** `https://api-web.nhle.com/`

**Path template:** `v1/gamecenter/{gameId}/play-by-play`

**URL template:** `https://api-web.nhle.com/v1/gamecenter/{gameId}/play-by-play`

**Path parameters:**
|name   |regex |
|:------|:-----|
|gameId |\d+   |

**Query parameters (documented):** (none)

---

## gamecenter_right_rail
**Base URL:** `https://api-web.nhle.com/`

**Path template:** `v1/gamecenter/{gameId}/right-rail`

**URL template:** `https://api-web.nhle.com/v1/gamecenter/{gameId}/right-rail`

**Path parameters:**
|name   |regex |
|:------|:-----|
|gameId |\d+   |

**Query parameters (documented):** (none)

---

## meta_game
**Base URL:** `https://api-web.nhle.com/`

**Path template:** `v1/meta/game/{gameId}`

**URL template:** `https://api-web.nhle.com/v1/meta/game/{gameId}`

**Path parameters:**
|name   |regex |
|:------|:-----|
|gameId |\d+   |

**Query parameters (documented):** (none)

---

## score
**Base URL:** `https://api-web.nhle.com/`

**Path template:** `v1/score/{date}`

**URL template:** `https://api-web.nhle.com/v1/score/{date}`

**Path parameters:**
|name |regex                      |
|:----|:--------------------------|
|date |[0-9]{4}-[0-9]{2}-[0-9]{2} |

**Query parameters (documented):** (none)

---

## score_now
**Base URL:** `https://api-web.nhle.com/`

**Path template:** `v1/score/now`

**URL template:** `https://api-web.nhle.com/v1/score/now`

**Path parameters:** (none)

**Query parameters (documented):** (none)

---

## scoreboard
**Base URL:** `https://api-web.nhle.com/`

**Path template:** `v1/scoreboard/{date}`

**URL template:** `https://api-web.nhle.com/v1/scoreboard/{date}`

**Path parameters:**
|name |regex                      |
|:----|:--------------------------|
|date |[0-9]{4}-[0-9]{2}-[0-9]{2} |

**Query parameters (documented):** (none)

---

## scoreboard_now
**Base URL:** `https://api-web.nhle.com/`

**Path template:** `v1/scoreboard/now`

**URL template:** `https://api-web.nhle.com/v1/scoreboard/now`

**Path parameters:** (none)

**Query parameters (documented):** (none)

---

## wsc_game_story
**Base URL:** `https://api-web.nhle.com/`

**Path template:** `v1/wsc/game-story/{gameId}`

**URL template:** `https://api-web.nhle.com/v1/wsc/game-story/{gameId}`

**Path parameters:**
|name   |regex |
|:------|:-----|
|gameId |\d+   |

**Query parameters (documented):** (none)

---

## wsc_play_by_play
**Base URL:** `https://api-web.nhle.com/`

**Path template:** `v1/wsc/play-by-play/{gameId}`

**URL template:** `https://api-web.nhle.com/v1/wsc/play-by-play/{gameId}`

**Path parameters:**
|name   |regex |
|:------|:-----|
|gameId |\d+   |

**Query parameters (documented):** (none)

---

## partner_game_now
**Base URL:** `https://api-web.nhle.com/`

**Path template:** `v1/partner-game/{countryCode}/now`

**URL template:** `https://api-web.nhle.com/v1/partner-game/{countryCode}/now`

**Path parameters:**
|name        |regex |
|:-----------|:-----|
|countryCode |NA    |

**Query parameters (documented):** (none)

---

# Event

## ppt_replay
**Base URL:** `https://api-web.nhle.com/`

**Path template:** `v1/ppt-replay/{gameId}/{eventNumber}`

**URL template:** `https://api-web.nhle.com/v1/ppt-replay/{gameId}/{eventNumber}`

**Path parameters:**
|name        |regex |
|:-----------|:-----|
|gameId      |NA    |
|eventNumber |NA    |

**Query parameters (documented):** (none)

---

## ppt_replay_goal
**Base URL:** `https://api-web.nhle.com/`

**Path template:** `v1/ppt-replay/goal/{gameId}/{eventNumber}`

**URL template:** `https://api-web.nhle.com/v1/ppt-replay/goal/{gameId}/{eventNumber}`

**Path parameters:**
|name        |regex |
|:-----------|:-----|
|gameId      |NA    |
|eventNumber |NA    |

**Query parameters (documented):** (none)

---

# Playoff

## meta_playoff_series
**Base URL:** `https://api-web.nhle.com/`

**Path template:** `v1/meta/playoff-series/{year}/{seriesLetter}`

**URL template:** `https://api-web.nhle.com/v1/meta/playoff-series/{year}/{seriesLetter}`

**Path parameters:**
|name         |regex |
|:------------|:-----|
|year         |NA    |
|seriesLetter |NA    |

**Query parameters (documented):** (none)

---

## playoff_bracket
**Base URL:** `https://api-web.nhle.com/`

**Path template:** `v1/playoff-bracket/{year}`

**URL template:** `https://api-web.nhle.com/v1/playoff-bracket/{year}`

**Path parameters:**
|name |regex    |
|:----|:--------|
|year |[0-9]{4} |

**Query parameters (documented):** (none)

---

## playoff_series_carousel
**Base URL:** `https://api-web.nhle.com/`

**Path template:** `v1/playoff-series/carousel/{season}`

**URL template:** `https://api-web.nhle.com/v1/playoff-series/carousel/{season}`

**Path parameters:**
|name   |regex    |
|:------|:--------|
|season |[0-9]{8} |

**Query parameters (documented):** (none)

---

## schedule_playoff_series
**Base URL:** `https://api-web.nhle.com/`

**Path template:** `v1/schedule/playoff-series/{season}/{seriesLetter}`

**URL template:** `https://api-web.nhle.com/v1/schedule/playoff-series/{season}/{seriesLetter}`

**Path parameters:**
|name         |regex    |
|:------------|:--------|
|season       |[0-9]{8} |
|seriesLetter |\w       |

**Query parameters (documented):** (none)

---

# Draft

## draft_picks
**Base URL:** `https://api-web.nhle.com/`

**Path template:** `v1/draft/picks/{year}/{round}`

**URL template:** `https://api-web.nhle.com/v1/draft/picks/{year}/{round}`

**Path parameters:**
|name  |regex      |
|:-----|:----------|
|year  |[0-9]{4}   |
|round |[0-9]{1,2} |

**Query parameters (documented):** (none)

---

## draft_picks_all
**Base URL:** `https://api-web.nhle.com/`

**Path template:** `v1/draft/picks/{year}/all`

**URL template:** `https://api-web.nhle.com/v1/draft/picks/{year}/all`

**Path parameters:**
|name |regex    |
|:----|:--------|
|year |[0-9]{4} |

**Query parameters (documented):** (none)

---

## draft_picks_now
**Base URL:** `https://api-web.nhle.com/`

**Path template:** `v1/draft/picks/now`

**URL template:** `https://api-web.nhle.com/v1/draft/picks/now`

**Path parameters:** (none)

**Query parameters (documented):** (none)

---

## draft_rankings
**Base URL:** `https://api-web.nhle.com/`

**Path template:** `v1/draft/rankings/{year}/{rankingCategory}`

**URL template:** `https://api-web.nhle.com/v1/draft/rankings/{year}/{rankingCategory}`

**Path parameters:**
|name            |regex |
|:---------------|:-----|
|year            |NA    |
|rankingCategory |NA    |

**Query parameters (documented):** (none)

---

## draft_rankings_now
**Base URL:** `https://api-web.nhle.com/`

**Path template:** `v1/draft/rankings/now`

**URL template:** `https://api-web.nhle.com/v1/draft/rankings/now`

**Path parameters:** (none)

**Query parameters (documented):** (none)

---

## draft_tracker_picks_now
**Base URL:** `https://api-web.nhle.com/`

**Path template:** `v1/draft-tracker/picks/now`

**URL template:** `https://api-web.nhle.com/v1/draft-tracker/picks/now`

**Path parameters:** (none)

**Query parameters (documented):** (none)

---

# Other

## location
**Base URL:** `https://api-web.nhle.com/`

**Path template:** `v1/location`

**URL template:** `https://api-web.nhle.com/v1/location`

**Path parameters:** (none)

**Query parameters (documented):** (none)

---

## network_tv_schedule
**Base URL:** `https://api-web.nhle.com/`

**Path template:** `v1/network/tv-schedule/{date}`

**URL template:** `https://api-web.nhle.com/v1/network/tv-schedule/{date}`

**Path parameters:**
|name |regex                      |
|:----|:--------------------------|
|date |[0-9]{4}-[0-9]{2}-[0-9]{2} |

**Query parameters (documented):** (none)

---

## network_tv_schedule_now
**Base URL:** `https://api-web.nhle.com/`

**Path template:** `v1/network/tv-schedule/now`

**URL template:** `https://api-web.nhle.com/v1/network/tv-schedule/now`

**Path parameters:** (none)

**Query parameters (documented):** (none)

---

## partner_game_now
**Base URL:** `https://api-web.nhle.com/`

**Path template:** `v1/partner-game/{countryCode}/now`

**URL template:** `https://api-web.nhle.com/v1/partner-game/{countryCode}/now`

**Path parameters:**
|name        |regex |
|:-----------|:-----|
|countryCode |NA    |

**Query parameters (documented):** (none)

---

## postal_lookup
**Base URL:** `https://api-web.nhle.com/`

**Path template:** `v1/postal-lookup/{postalCode}`

**URL template:** `https://api-web.nhle.com/v1/postal-lookup/{postalCode}`

**Path parameters:**
|name       |regex |
|:----------|:-----|
|postalCode |NA    |

**Query parameters (documented):** (none)

---

## smartlinks
**Base URL:** `https://api-web.nhle.com/`

**Path template:** `v1/smartlinks`

**URL template:** `https://api-web.nhle.com/v1/smartlinks`

**Path parameters:** (none)

**Query parameters (documented):**
|name   |type   |
|:------|:------|
|handle |string |

---

## where_to_watch
**Base URL:** `https://api-web.nhle.com/`

**Path template:** `v1/where-to-watch`

**URL template:** `https://api-web.nhle.com/v1/where-to-watch`

**Path parameters:** (none)

**Query parameters (documented):**
|name    |type   |
|:-------|:------|
|include |string |