# FRC-2026-Mock-Kickoff-Game-Playing-Algorithm

Link to Website: https://steminreallife.github.io/FRC-2026-Mock-Kickoff-Game-Playing-Algorithm/

This is an algorithm that plays the FRC 2026 Mock Kickoff Game made by FRC Team 5572

Rack n' Roll is a 2:30 match between two alliances of 3 robots, red and blue. Robots hang inflatable tubes on a central structure called the RACK, and you score mainly by making long unbroken ROWS of your color.

The field

The RACK sits in the middle of the field. It holds 3 SPIDERS, at about 24 in (LOW), 58 in (MID) and 92 in (HIGH). Each SPIDER has 8 legs, so there are 24 scoring legs. The legs line up in 8 columns, and the SPIDERS hang from chains, so they swing when hit.
Each leg holds up to 2 tubes: an inner one (hung first) and an outer one (hung on top).
Each alliance has a HAB PLATFORM at its own end with 3 levels, plus 2 DEPOTs of RINGERS beside it.

The game pieces (per alliance)

18 RINGERS: plain tubes in your color. Robots pick up 10 from the DEPOTs, and human players feed the other 8 through CHUTEs in the wall or by throwing them over it.
3 KEEPERS: your color with white bands. Each robot can preload one, and it only counts if hung during AUTO.
2 SPOILERS: black tubes that fill a leg but score for nobody, used to block the other alliance.

A robot can only carry 1 tube at a time.

How the match runs

AUTO (15 seconds): robots start on HAB Level 1 or 2 and drive themselves. Leaving the HAB zone scores 3 points from Level 1 or 6 from Level 2. Robots try to hang their KEEPER, and any KEEPER not hanging when AUTO ends is removed. Crossing the center line is a foul.
TELEOP (2:15): drivers take over, collect RINGERS and SPOILERS, and hang them on the RACK.
END GAME (last 30 seconds): robots climb their HAB for 3, 6 or 12 points (Levels 1–3). A robot can also be carried up by a partner.

How RACK scoring works

Who owns a leg: the inner tube decides. A RINGER or KEEPER scores the leg for its color, and a SPOILER scores it for no one. Nothing hung later changes that.
ROWS: adjacent legs of your color form a ROW. Rows run around a SPIDER (leg 8 touches leg 1) or up and down a column. A ROW of $n$ legs is worth $2^n$, so a ROW of 4 is 16 points and a ROW of 8 is 256. A scored leg in no row is a SINGLETON worth 2.
SUPERCHARGED: if all 24 legs hold a tube at the end of the match, the RACK is SUPERCHARGED for both alliances. Then a matching outer RINGER makes its leg count as 2 legs in its rows, or 3 if the inner tube is a KEEPER. Because rows double with every leg, a few covered legs can multiply a score hugely, which is how your 524,320-point win happened.

Ranking points

Win: 3 RP. A tie is worth 1.
AUTO RP: every robot leaves the HAB zone in AUTO and at least 1 KEEPER is hanging.
DOCKING RP: 15+ climb points.
WEB RP: a ROW of 4 or longer.

Key rules

No de-scoring: you can't knock tubes off the RACK, even by accident, though a knocked-off tube still counts. Doing it on purpose is a MAJOR FOUL and a yellow card.
Hang your own color: you can't hang the other alliance's RINGERS or KEEPERS.
KEEPERS are AUTO only: a KEEPER hung during TELEOP scores like a SPOILER.
Human players: they can't feed tubes during AUTO.
