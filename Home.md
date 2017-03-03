Checklist for creating a new package release:

Review UpdateLog records.  
- All "create" objects tied to the package are added if they're not already in there.
- The "delete" records who are in the package manifest get marked "deleted" in the next manifest of the next release.