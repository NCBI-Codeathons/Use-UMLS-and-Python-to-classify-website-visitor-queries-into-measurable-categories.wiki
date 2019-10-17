A GA custom report was created for internal site search, as a flat table with the first three columns below selected as dimensions, with a filter on Start page.

### Example

| Start page       | Search term  | Date     | Session ID             | Total unique searches |
| ---------------- | ------------ | -------- | ---------------------- | --------------------- |
| www.nlm.nih.gov/ | Cancer       | 20191002 | 1590059002233.uon03pwr | 1 (0.00%)             |
| www.nlm.nih.gov/ | bacteriology | 20191002 | 1549347472382.zurt2js8 | 1 (0.00%)             |

### Data dictionary

| Column                | Description                                                      |
| --------------------- | ---------------------------------------------------------------- |
| Start page            | Where the person was within the site when they executed a search | 
| Search term           | Term that was searched, but converted to lower case              |
| Date                  | Date of the search                                               | 
| Session ID            | Anonymized identifier for this user's visit                      | 
| Total unique searches | Term that was searched, but converted to lower case              | 
