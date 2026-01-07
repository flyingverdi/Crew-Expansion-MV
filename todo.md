# Loyalty Stat
Needs to apply to all crew, starts at 50 on scale 0-100 like standard health. Bar on right side of crew portrait, colored red -> yellow -> green like health + text tooltip on hover.
- Mutinous: 0-10, chance to turn against you at the beginning of every fight and become an enemy
- Disloyal: 11-30, small chance to refuse any orders (higher chance for dangerous orders like fighting fire/fixing breaches/fighting enemies) or run away if a ship of their race jumps away alive during battle
- Neutral: 31-70, small chance to refuse dangerous orders, won't run away
- Loyal: 70-99, extremely small chance to refuse dangerous orders
- Ride Or Die: 100, bar turns gold or white? stat no longer decreases + will never refuse orders

Crew should start with a loyalty score based on their species' friendliness to the Federation.

Hostile, starts with 30 loyalty (Disloyal):

Neutral, starts with 50 loyalty (Neutral):

Friendly, starts with 70 loyalty (Loyal):

Note that all of these other than neutral start on the edge of zones: first impressions may matter more in terms of your overall relationship with the crew member!

Things that increase loyalty:
- Resting at beacons (new option for crew rest in empty beacon menu or just automatically on empty beacon?), increase of 10 or 15 per rest?
- Assigning crew to positions they like, +0.5/won battle
- Assigning crew in the same room as their friends, +0.25/won battle

Things that decrease loyalty:
- Dangerous orders (extinguishing fires, repairing breaches, fighting enemies), perhaps -0.1/damage point taken?
- Making crew fight their mind controlled friends (perhaps extra penalty), 
- Letting them die (clonebay) or get extremely low on health (medbay and infusion bay), perhaps under 10?
- Assigning crew to positions they dislike, -0.5/battle
- Assigning crew in the same room as their enemies, -0.25/battle
- Dismissing or losing crew's friends, -10


# Likes and Dislikes
Crew have liked and disliked positions on ships, up to 2 likes and 2 dislikes. 70% chance of the first like/dislike and 20% of a second like/dislike. Each category (like and dislike) is rolled separately.

Positions include:
- Weapons
- Engines
- Shields
- Doors
- Piloting
- Sensors

Maybe in the future expand for More Mannable Systems?

Crew in a Liked position learn the associated skill (if there is one) 1.2x faster and increases loyalty at the rate of 0.5/battle.

Crew in a Disliked position only learn the associated skill at 0.8x the usual rate and decrease loyalty at the rate of 0.5/battle.


# Friendships and Enemies
Crew can become friends or enemies with other crew.

Friendship is a random mechanic moderated by the overall loyalty on your ship, with a very small chance for crew to become friends at each beacon jump if they are stationed in adjacent rooms. Friendship chance increases slightly with some measure of average loyalty on your ship, e.g. (sum of loyalties)/(number of crewmembers) * some scaling factor is added to the per beacon chance.
If you pay attention to your crew and give them what they need, you could reap the benefits.
When friends are together in a room, both crew members gain:
- +5% health
- +5% damage
- +5% repair speed

Enemies can also happen randomly per beacon to crew in adjacent rooms, with a smaller chance than friends. Enemy chance is also impacted by average loyalty, e.g. (sum of loyalties)/(number of crewmembers) * some scaling factor is subtracted from the per beacon chance. If you foster a culture of disloyalty on your ship and don't pay attention to your crew's needs, you get the following penalties when 2 enemies are in the same room:
- -5% health
- -5% damage
- -5% repair speed
