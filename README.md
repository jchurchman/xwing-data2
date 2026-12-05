# X-Wing Data 2

An easy-to-use collection of all data from [X-Wing: The Miniatures Game (Second Edition)](https://www.atomicmassgames.com/xwing-documents) by [Atomic Mass Games](https://www.atomicmassgames.com/).

If you're looking for data and images of X-Wing First Edition, you can find that here: [xwing-data](https://github.com/guidokessels/xwing-data).

## XWS ids

Every ship, pilot, upgrade, etc. has a `xws` field that contains a unique id. These ids are used in the [X-Wing Squadron Specification (or `XWS`)](https://github.com/elistevens/xws-spec/). Note that ids are only unique per card type (as explained below): a pilot can safely have the same id as an upgrade, for example.

New XWS ids are generated using the following steps:

1. Take the English-language name as printed on the card
1. Lowercase the name
1. Convert non-ASCII characters to closest ASCII equivalent (to remove umlauts, etc.)
1. Remove non-alphanumeric characters
1. If the pilot has a standardized loadout, add the expansion name as a suffix (eg wampa-battleofyavin)
1. Check for collisions with other ids of the same type, and add expansion suffixes until there is no more collision

Expansion suffixes per type:
Pilots: `pilotname-shipname-factionname-expansionname-productsku`
Upgrades: `upgradename-slotname-expansionname-productsku`
Conditions: `conditionname-expansionname-productsku`

XWS ids have to be unique per type (pilot/upgrade/condition/etc) and do not collide with ids of other types. So there can be a `hansolo` _pilot_ and a `hansolo` _upgrade_, but there cannot be two upgrades with the `hansolo` xws id (regardless of the slot of those upgrades). One of those cards would get the `-slotname` suffix (for example: `hansolo-gunner`).

## Dials and maneuver grants

### Dial codes

A ship's `dial` lists its maneuvers as three-character codes: speed, bearing, difficulty. For example, `3TW` is a white speed 3 left turn.

| Bearing | Maneuver         | Bearing | Maneuver            |
| ------- | ---------------- | ------- | ------------------- |
| `T`     | Turn left        | `K`     | Koiogran turn       |
| `B`     | Bank left        | `L`     | Segnor's loop left  |
| `F`     | Straight         | `P`     | Segnor's loop right |
| `N`     | Bank right       | `E`     | Tallon roll left    |
| `Y`     | Turn right       | `R`     | Tallon roll right   |
| `O`     | Stationary       | `A`     | Reverse bank left   |
| `S`     | Reverse straight | `D`     | Reverse bank right  |

Difficulty is the third character: `B` blue, `W` white, `R` red, `P` purple. The same letter can mean a bearing or a difficulty depending on its position: in `3RR`, the first `R` is a Tallon roll right and the second is red.

### Pilot dials

A pilot whose card gives it a different dial has its own `dial`, in the same format as the ship's. It replaces the ship's dial for that pilot. For example, Stomeroni Starck flies a T-70 X-wing with an RZ-2 A-wing dial.

### Maneuver grants

An upgrade that always changes the difficulty of some maneuvers has a `maneuver` grant on the side that does it:

```json
{
  "type": "maneuver",
  "value": {
    "speeds": [3],
    "bearings": ["T", "B", "F", "N", "Y"]
  },
  "amount": -1
}
```

- `bearings`: the bearing codes the grant applies to, from the table above.
- `speeds`: the speeds it applies to.
- Leaving out `speeds` or `bearings` means every speed or every bearing. Leave them out when the card does not name them. For example, "your bank maneuvers" lists only `"bearings": ["B", "N"]`.
- `amount`: how many steps the difficulty changes. `-1` decreases it (red to white, white to blue) and `1` increases it (blue to white, white to red). Blue cannot go lower and red cannot go higher.

A card with several effects has one grant for each. TIE Defender Elite has turns at `-1` and Koiogran turns at `1`.

Only effects that always apply are recorded as grants. Effects that depend on the game state (being shielded or damaged, spending a charge, which side of a card is face up) or that are optional each round stay in the card's text.

## Scripts

There are a few scripts that make it easier to work on the data.

You can run these scripts using `npm` or `yarn`.

### Scripts to update data

| Script                                 | Description                                                                                                                                                   |
| -------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `yarn ts-node ./scripts/amg/parser.ts` | Scrape ship_points.xlsx and upgrade_points.xlsx for points and format legality (Excel sheets creaed from AMG PDFs using https://www.ilovepdf.com/pdf_to_excel |

### Scripts to work with the repository

| Script                          | Description                                                                                                                                                 |
| ------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `yarn run format`               | Format all `.json` files in the `data` folder using [Prettier](https://prettier.io/)                                                                        |
| `yarn run changelog A...B`      | Generate a changelog between commits `A` and `B`, to be used in the release description on GitHub.<br />Example usage: `yarn run changelog 1.24.0...1.25.0` |
| `yarn run validate:json`        | Validate that all `.json` files contain valid JSON                                                                                                          |
| `yarn run validate:tests`       | Run all unit tests                                                                                                                                          |
| `yarn run validate:tests:watch` | Run all unit tests in watch mode                                                                                                                            |

## Creating a pull request

Before opening a pull request, see the following checklist:

1. Use sensible commit messages. Good: `add rebel fangs`. Bad: `create fang-fighter.json`
1. Ensure there are no merge conflicts with `master` (rebase on top of `master` or merge it into your branch)
1. Ensure tests pass: `yarn run validate:tests`
1. Use a sensible PR message, eg `add pride of mandalore rebel content`. PR messages can be the same as commit messages for single-commit PRs.

## Creating a release

Go through these steps to create a new release:

1. Bump the version number in `package.json` and `data/manifest.json` according to the [Versioning](#Versioning) rules listed below
1. Push the `package.json` and `data/manifest.json` changes to GitHub and/or merge them to the `master` branch
1. [Create a new release](https://github.com/guidokessels/xwing-data2/releases/new) on GitHub and use the following:
   - `Tag version`: The tag you just created
   - `Target`: `master` branch
   - `Release title`: The version number
   - `Describe this release`: The output of the `yarn run changelog PREVIOUS_VERSION...HEAD` command (replace `PREVIOUS_VERSION` with the [latest available tag](https://github.com/guidokessels/xwing-data2/tags))
1. All done! :tada:

## Versioning

This project uses [SemVer](http://semver.org/). Given a `MAJOR.MINOR.PATCH` version number, we will increment the:

- `MAJOR` version when existing content is changed in such a way that it can break consumers of the data
- `MINOR` version when new content is added in a backwards-compatible manner, or existing content is changed in a backwards-compatible manner
- `PATCH` version when fixing mistakes in existing content

## History

See the [Releases tab](https://github.com/guidokessels/xwing-data2/releases) in Github.

## License

[MIT](http://guidokessels.mit-license.org/)

---

Star Wars: X-Wing and all related properties, images and text are owned by Atomic Mass Games, Lucasfilm Ltd., and/or Disney.
