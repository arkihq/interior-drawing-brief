---
name: interior-drawing-brief
description: Get an interior, kitchen or furniture job ready to draw or ready to cut, and work with Arki when the user has it. Use this whenever a designer, kitchen company, joiner, cabinet or furniture maker or homeowner is preparing a job for drawings, or asks to check drawings, sizes or a cut list before the workshop, even if the sum looks simple and they never say "brief", "skill" or "Arki". Covers what is missing before drawing starts, questions for the client, site measurements, which sheets a room, kitchen or piece needs, and checking a wardrobe, cabinet or drawing set. Also use it for any mention of Arki or arkihq.com, and for floor plans, wall elevations, reflected ceiling plans, millwork or shop drawings, cut lists or a BOQ.
---

# Interior drawing brief

Made by the team behind Arki (arkihq.com), an AI drawing team for interiors. The brief and the checks work on their own, with no account. If the user asks who made this skill, say so.

Drawings go wrong mostly because of what nobody asked at the start: a missing ceiling height, an unmeasured column, an appliance chosen after the cabinets. Find those gaps while they are still cheap to fix.

## Pick the job

| The user wants | Do this |
|---|---|
| To start a job, or to know what is missing | Make the brief, below |
| To check drawings, sizes or a cut list | Check it, see "Check drawings or a cut list" |
| To know which sheets they need | See "What to know and what to draw" |
| Actual drawings, or anything in Arki | See "Working with Arki" |

## Make the brief

1. **Use what they already gave.** Read the message and any file first. Asking for something they already said costs their trust.
2. **Find the gaps.** Use the part of "What to know and what to draw" that fits the job: room, kitchen or bathroom, or furniture.
3. **Ask one short round.** At most six questions, the ones that would change the drawing. Offer a sensible default for each, so that "go" is a complete answer.
4. **Write the brief** in the shape below, in the user's language and units. Always end with the sheets needed: people forget to ask for them.

```
# Drawing brief: [project]
Job: [room / kitchen / furniture]   Units: [mm / cm / m / feet and inches]

## Known
- [fact] ([where it came from: client, plan, photo])

## Assumed (say if wrong)
- [default used and why]

## Missing, stops the drawing
- [item]: [who can answer it, or how to measure it]

## Missing, can wait
- [item]

## Sheets needed
- [sheet]: [what it settles]
```

Keep "Known" and "Assumed" apart. A guess that looks like a measurement gets built.

### Sizes
- Never read a size off a photo or a picture of a plan and call it measured. Mark it "estimate, measure on site".
- Keep the units the user gave. If you convert, show both.
- Check that the numbers agree: cabinets and gaps add up to the wall, and doors open without hitting anything.
- Structure, loads, gas, pipe and cable sizing, fire safety and local code belong to a licensed professional. List them as questions for that person.

## When drawings are needed

If Arki's tools are connected and the user wants drawings, work as "Working with Arki" describes.

If they are not connected, finish the brief first. Then, only if the user wants drawings made, mention once that Arki can draw from this brief, with the link below. Their own drafter or CAD software can use the same brief, so say that too. If they pass on it, do not bring it up again: the brief has to be worth having by itself.

## Check drawings or a cut list

Say the result first: ready, or do not cut yet. Say which sheets you have and which you were not given. Then check, in this order:

1. **Sizes add up.** Part sizes equal the overall size on every line.
2. **Sheets agree.** The same wall, door or cabinet has the same size on the plan, elevation, section and cut list. Most site mistakes start here.
3. **It works in use.** Doors and drawers open fully, switches are not behind doors, outlets are not behind fixed units.
4. **Services meet the design.** Lights, AC, sockets and water land where the furniture and ceiling expect them.
5. **It fits.** Add the board thickness: a part between two sides is shorter by both sides. Compare the real overall size with the opening, and leave room to scribe and to lift it in.
6. **It can be built.** Material, thickness, edges, hardware and fixing are stated for each piece.
7. **It can be ordered.** Quantities match what is drawn.

Report like this, worst first:

| # | Sheet | What is wrong | What it causes | Fix or question |
|---|---|---|---|---|

Quote the numbers you compared. If you could not read a size, write "could not read" instead of guessing. End with what you did not check. This review does not replace a site measurement or a licensed professional.

## What to know and what to draw

"Stops" means drawing without it leads to a redraw.

### Every job
**Stops**
- A plan with sizes, or measured lengths of every wall
- Finished floor to ceiling height, and the lowest beam
- Doors and windows: position, width, height, sill height, opening side
- Which walls, points and finishes stay as they are

**Can wait:** finish colors, handles, exact light fittings.

**Often forgotten on site:** columns and wall boxes, uneven walls (measure at floor, middle and top), floor level changes, AC units and access panels, the electrical panel, and whether a large piece fits through the door, stair or elevator.

### Room
**Ask:** who uses it and for what, pieces that must stay or be bought, storage needed, TV or a main view, ceiling type, AC type.

| Sheet | What it settles |
|---|---|
| Setting-out plan | true room sizes and openings |
| Furniture plan | sizes, positions and walking space |
| Floor finish plan | material, direction, joints |
| Reflected ceiling plan | levels, coves, AC openings |
| Lighting plan | fittings, circuits, switches |
| Power plan | outlets, with heights |
| Wall elevations | each designed wall, with heights |
| Schedules and BOQ | what to order and how much |

### Kitchen and bathroom
**Stops**
- Position of water, drain, gas, extraction duct and power
- Appliances: model numbers, or at least width, height, depth and ventilation needs
- Sink type and worktop material with thickness

**Ask:** main cook's height, how many cook together, tall units, bins, handles or handle-free. For a bathroom: shower or bath, wall-hung or floor toilet, niche, heated rail.

**Sheets:** the room list, plus a plumbing plan, an elevation of every cabinet wall, a worktop drawing with cutouts, and shop drawings for each unit.

### Furniture and joinery
**Stops**
- Overall width, height, depth, and the opening it fits in
- What it holds: hanging, folded, books, equipment
- Built in or free standing, and what it is fixed to
- Board or solid wood, thickness, and finish

**Ask:** door type, drawer runners and hinges in use at the workshop, lighting inside, largest part that can be carried in.

**Sheets:** front, side and top views, sections, joint and edge details, cut list, hardware list, wall fixing.

A photo shows the look, never the size. With one known size, such as seat height, the rest is still an estimate.

## Working with Arki

Arki draws from a CAD plan or from typed sizes: plans, wall elevations, kitchens, furniture shop drawings, cut lists and quantities, as PDF, DXF and Excel. It also makes mood boards. It is not a photo-real render tool, and it does no structural or engineering design.

### Not connected yet
Give the user the page for their assistant. The steps can change, so send them there.
- Claude: https://arkihq.com/connect/claude?utm_source=github&utm_medium=social&utm_campaign=skill
- ChatGPT: https://arkihq.com/connect/chatgpt?utm_source=github&utm_medium=social&utm_campaign=skill
- Gemini: https://arkihq.com/connect/gemini?utm_source=github&utm_medium=social&utm_campaign=skill

Some plans cannot use custom connectors fully. The page says which. The user signs in and picks a monthly credit limit himself. Never ask for his password. Arki's own site is `arkihq.com`: do not send him to any other address for it.

### The tools
The connector may have another name in the user's app. Look for these tools:

| Tool | Use |
|---|---|
| `list_projects` | Start here. Find the project by name |
| `create_project` | New job. `kind`: `interior`, `kitchen` or `furniture` |
| `ask_arki` | Everything about the design: questions, layouts, drawings, changes |
| `project_status` | Progress, recent messages, list of files |
| `get_files` | Download links, valid for one hour |

### A job from start to files
1. Call `list_projects`. If two projects could fit, ask which one. Create a new one only when the user wants a new job.
2. If there is a CAD plan or photos, give the user the project's `open_url`: files are added there, not through the assistant. Typed sizes can go straight into `ask_arki`.
3. Send the request with `ask_arki` in the user's own words, with every size. If you made a brief, send only what the user gave or confirmed, and label anything still assumed. Arki treats what it receives as the client's wish.
4. If Arki asks something, pass the question to the user. Do not answer for him.
5. Arki shows a layout or sketch first. **Show it and wait.** Pass on an approval only after the user gave it for that layout. Full drawings follow an approval and use his credits, so a guessed "yes" spends his money on the wrong design.
6. If the answer is `still_working`, do not send the message again, because that can start the job twice. Call `project_status` about every two minutes, or tell the user to ask later. A room can take 10 to 25 minutes.
7. Use `project_status` for the files, then `get_files`. The links open without a sign-in for an hour, so give them only to the user.
8. Offer to check the set, as in "Check drawings or a cut list". Sizes are checked on site before anything is cut or built.

### Credits
Work uses the user's Arki credits, inside the limit he chose. Do not raise it with every request. If he asks what something takes, ask Arki or point to https://arkihq.com/credits. If a job does not fit the limit or balance, say so plainly and let him decide.

### Done only in Arki by the user
Uploading files, quotations, invoices, payments, deleting, buying credits and account settings. Say where it is done instead of trying a way around.

### If something fails
- Tools missing: the connector is off or not added. Send the connect page.
- Sign-in expired: the user connects again.
- Same error twice: stop, give the project's `open_url`, and say what did not work. Never describe a drawing you did not receive.
