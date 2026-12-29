# Canonical research query (verbatim — the gospel for every step)

Every researcher, critic and writer must re-read this file before finishing and check their output
serves EVERY item in it. Decisions made after the first message override earlier wording (see bottom).

Also read: `C:\Users\Naman Sinha\Desktop\Parking\CONTEXT.md` (project crux, colleague's proposal
summary, site facts, decision log) and `C:\Users\Naman Sinha\Desktop\Parking\pending.md`.
Colleague's proposal PDF (floor mapping for B-1): `C:\Users\Naman Sinha\Downloads\Live parking availability for the UC basement.pdf`

---

## Message 1 (verbatim)

> now after the project EKI we are assigned for the parking, so basically our university has 4 parking places as of now, one is BK building inside HL, another is GICT building it has 2 one for staff and one for students in one place, for staff its 2 wheeler and 4 wheeelrr speread out, then its SAS but its closed as of now for kids, and then theres UC with 2 basement levels, (students only have 2 wheeler parking) only 4 wheeler are for prof in UC 2 floows and GICT. I want you to research online, since alot of parking is in openground, scrattered if you see the GICT photos or satellite maps etc etc,  i will obv attach pictures and videos later on, keep it into a pending.md file. We need to start with the UC parking 2 floowrs in basement of UC, basically be able to track every vechile (its number plate) so we know in ech floor how many car, which car, at what time (car and bike both even if i say just car), so every floor has limited car and 2 wheeler parking so we mae a webapp as well as have a board that updates on the gate showing live parking avaiable. IT HAS TO BE VERY VERY PRICE, THE MOMET THE CAR OR BIKE LEAVES PARKING ENSURING THROUGHLY, THEN ONLY WILL IT SHOW THE EXACT LOCATION OF AVAIABL STOP IN WEBAPP AND IN THE SCREEN/COUNTER OUTSIDE THE GATE IT WILL UPDATE, IT HAS TO BE VERY PRECISE, VERY LEAST LATENCY, CANT APPROX ERRORS AND IVE ATACHED DOC MADE BY A COLLEUGE, IT HAS FLOOR MAPPING. IDK IF WE USE YOLO VIA CAMERAS OR HAVE SENSORS OR SOMETHNG ELSE OR BOTH YOLO + SENSOR BUT IT HAS TO BE COST EFFECTIVE IN THE LONGER RUN ENSURING ITS CHEAPER THAN WHAT THE VENDOR CAN PROVIDE, EFFIENCIET, EASILY SCALABLE AND THE ARCHITECTURE WE DECIDE NEEDS TO BE OPTIMISED THROUGHLY, SINCE THE UNIVERSITY HAS IDK HOW MANY STUDETS PLU FACULTUY SO THE WEBAPP HAS TO BE SCALABLE, EVERY OPTION OF CHOOSING WHICH SERVICE FIREBASE OR WHATEVER ETC NEEDS TO BE THROUGHLY THOUGHT, SO UNDERSTAND IT, DO DEEP RESEARCH ABOUT THE UNIVERSITY AND PROCEED WITH DOCUMNTATION OF PLANNING SO I CAN GO THROUGH WHAT OPTIONS SEEM BEST, DO DEEP RESEARCH ONLINE, WEBURF, REDDIT, GITHUB, OTHER AREAS IF SOMEONE HAS MADE A PROJECT AND CHECK VENDOR PRICE AND OTHER AREAS.

## Message 2 (verbatim)

> KEEP IN MIND OF OTHER PARKINGS TOO SINCE LATER STAGES WE NEED TO WORK THERE TOO SO IT SHOULNT JUST BE LIMITED, OBV THERE CAN BE FEW CHANGES MADE BUT KEEP THE BIG PICTURE IN MIND, MAKE A CONTEXT.MD SO YOU NEVER FORGET THE CRUX AND MAIN POINTS EVER

## Message 3 (verbatim) — DECISION

> FINE NO NUMBER PLATE WILL BE READ THEN

## Message 4 (verbatim) — DECISION

> it is totally fine if the project is to be open sourced btw

## Message 5 (verbatim) — method

> https://github.com/jordan-gibbs/hyperresearch i still feel the research isnt done throughly via all the parameters i gave you and info i gave, along with all ways you could research. use this skill and do it throughly rigorously

---

## Effective requirements after decisions

- **No number plates are read.** "Which car" becomes anonymous: vehicle class (2W/4W), floor/zone/bay, entry/exit/occupancy timestamps.
- **Open-source is fine** → AGPL/GPL components (e.g., Ultralytics YOLO11/26) are allowed; choose on merit.
- Everything else in Message 1 and 2 stands: precision ("free only after the vehicle has definitely left", "can't approx errors"), exact free-slot location, gate board, least latency, cheaper than vendor long-run, efficient, scalable web app for whole university, every service choice justified, deep research about the university, multi-site big picture (UC → GICT open ground → BK in HL → SAS), and research across web, Reddit, GitHub, other project write-ups, vendor prices "and other areas".
