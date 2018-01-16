# 1 - Use the Trello flow when developping
Don't deploy a branch on production without testing it in staging, etc.

# 2 - "1 branch = 1 card"
Keep the branch as close as possible from the card description or update the card.

# 3 - Staging
When a feature works:
1. Merge on staging
2. Deploy on staging (!)
3. Test

# 4 - All the branch must be double-check by the other dev
* If the feature works as expected, it goes in `"Ready for prod deployement"` column
* Else, it goes in `"Needs Corrections"`

# 5 - The owner of the card is in charge of deployement
