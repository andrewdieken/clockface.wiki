## Model definitions

- `Branch` has one `PersonGroup`

- A `PersonGroup` consists of many Persons
- A `Person` is an `Employee`
- A `Person` belongs to one `PersonGroup`

- A `Person` has many `Faces`
- You can add a `Face` to a `Person`

## Setup for training facial recognition
1. Create `PersonGroup` for the Branch and get a `personGroupId`
2. Create `Person`
3. Add `Face` to `Person` (as many times as needed)
4. Repeat steps 2-3 until all `Employees` for the `Branch` have `Person` objects added to the `PersonGroup` of the `Branch`
5. Run `PersonGroup - Train`

## Identifying a face
6. Take a photo of the `Person`
7. Submit photo to `Face - Detect` and get a `faceId`
8. Run `Face - Identify` with parameters `faceId` (from step 7), `personGroupId` (from step 1)
