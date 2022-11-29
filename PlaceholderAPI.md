# Available placeholders

### Common
- `rounds`
- `kills`
- `shots`
- `grenades`
- `airstrikes`
### Arena stats (`%paintball_arena_<arena_name>:<stat>%`)
- all 'common' stats
### General stats (`%paintball_general_<stat>%`)
- all 'common' stats
- `money_spent`
- `average_players`
- `max_players`
### Player stats (`%paintball_player_<stat>%`)
- all 'common' stats
- `money_spent`
- `money`
- `points`
- `wins`
- `defeats`
- `draws`
- `kd`
- `deaths`
- `hitquote`
- `teamattacks`
- `hits`

# Examples

### Get amount of shots fired in arena named "big_arena":
`%paintball_arena_big_arena:shots%`

### Get total money spent:
`%paintball_general_money_spent%`

### Get player's number of wins (uses PAPI's player context):
`%paintball_player_wins%`