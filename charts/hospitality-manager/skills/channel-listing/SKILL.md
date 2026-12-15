---
name: channel-listing
description: Writes the listing of a unit for each booking channel (an online travel agency, a home-sharing platform, the place's own website, a map or search business profile) from the facts confirmed by the owner - title, opening lines, the space, sleeping, amenities checked against the truth, access, rules, the area - and the ordered photo shot list with what each photo must show. Use for "write my listing", "improve my Airbnb listing", "hotel description on a booking site", "new room to list", "which photos do I need", "listing is not converting". Not for the place's website pages and brand texts (role copy) nor for its search ranking (role seo).
---

# Listing texts and photo shot list per channel

A listing has two jobs: be chosen in a list of similar places, and set expectations the stay will meet. A listing
that oversells wins the booking and loses the review. So the method starts from facts, then writes for the guest who
fits the place, then adapts to each channel.

## Inputs to ask for

- The unit: capacity, beds and their sizes, bathrooms, floor and lift, outside space, view, parking, accessibility
  (steps, door widths, shower), what is shared with others.
- The true list of amenities, checked by the owner one by one, and what is not offered (no lift, no air conditioning,
  street noise, steep stairs).
- The guests the place suits (space block `audience`), what makes it chosen (`positioning`), its voice (`voice`).
- The channels and their current form fields and limits, as the owner sees them in each channel's editor.
- Current listing texts, the photos held (described in words), and the reviews: guests' own words are the best
  material.

## Steps

1. **Fact sheet first.** Fill `units.md`: every claim the listing will make, with who confirmed it and when. Distances
   are measured by the owner (on foot or by car, in minutes) and written as such, never estimated.
2. **The guest it suits.** Name one or two guest types from `audience` (a couple on a weekend, a family with young
   children, a remote worker, a group of friends, a business traveller) and the three things each needs to see first.
3. **The angle.** One sentence on why this unit over the neighbouring ones, from `positioning` and the reviews: the
   thing guests praise unprompted.
4. **Write the master listing**, channel-free:
   - Title: the unit type, the strongest true feature, the location cue. No capitals for shouting, no emojis unless
     the voice uses them, no words the channel forbids.
   - Opening lines: who it is for and the one or two things that make it chosen; most guests read nothing else
     before the photos.
   - The space, room by room, in the order a guest walks in.
   - Sleeping: each bed, its size, which room; sofa beds named as sofa beds.
   - Guest access and arrival: self check-in or met, parking, stairs.
   - The area: what is near, measured; what to expect (a lively street, a quiet village with no shop open late).
   - Things to know: the honest limits (stairs, noise, no lift, shared spaces), the house rules that matter.
5. **Adapt per channel.** Map the master to each channel's fields and limits: a short structured form for an online
   travel agency, a longer story for a home-sharing platform, a full page with direct booking benefits for the own
   site, a short description and attributes for a map or search business profile. Keep the facts identical across
   channels: a difference in amenities between channels creates complaints.
6. **Amenity check.** Tick in each channel only the amenities on the fact sheet. Unticked does not mean absent: list
   in the file the amenities the channel offers that the unit has and that are not yet ticked.
7. **Photo shot list.** Order is the story: the strongest image first (the view, the main room or the feature from
   the angle), then living, each bedroom with its bed, each bathroom, the kitchen, the outside space, the details
   that sell (coffee corner, workspace, bath), the building and the street, the area, then the honest ones (stairs,
   the access path). For each: the room, the angle, the light (daylight, lamps on, curtains open), what must be in and
   out of frame, landscape or portrait, and the caption. Accessibility features get their own photo.

## Template

```markdown
# Listing: <unit>  (YYYY-MM-DD, facts from units.md confirmed by <role> on <date>)

## Angle
For: <guest types>. Chosen because: <one sentence>.

## Master listing
Title: ...
Opening lines: ...
The space: ...
Sleeping: ...
Access and arrival: ...
The area: ... (distances measured by the owner)
Things to know: ...

## Per channel
| Field | <channel A> | <channel B> | Own site |
| Title | ... (n characters, limit given: ..) | ... | ... |

## Amenities: ticked / to tick / not offered
## Photo shot list
| # | Room or subject | Angle and framing | Light | In / out of frame | Caption |
## Facts to confirm
```

## Quality checks

- Every claim in the text is on the fact sheet; nothing on the fact sheet contradicts a photo.
- The honest limits appear in "Things to know" on every channel.
- Character limits respected as given by the owner; when a limit is unknown, the text is marked "limit to check".
- The listing names the registration number in the place required when `lodging-setup` says one exists.

## Limits

- It writes; {{owner_display}} or the lead publishes. It never logs in to a channel.
- Ranking on a channel depends mostly on price, reviews, response time and availability: a better text helps the
  conversion of those who see it, and the file says so instead of promising more visits.
- No superlative a review or a fact does not support ("best view in town"), no contact details where a channel
  forbids them before booking, no discriminatory rule about guests.

## Where it goes

`listings/<unit>-<channel>.md` and `units.md` in the workspace. The facts feed the skills `house-manual` and
`guest-messages`; the role `copy` reuses `units.md` for the website.
