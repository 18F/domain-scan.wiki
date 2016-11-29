
This page documents is the current process for a11y scans and what it should be.  It's far from perfect and we intend to streamline it asap, but for now, here it is, warts and all:  

## Ideal Workflow

Phase 1:   
1. Download the domain scan repo locally.  
2. Switch to the `make-lambda-optional` branch.  
3. Copy the [current federal dotgov list](https://github.com/GSA/data/blob/gh-pages/dotgov-domains/current-federal.csv) in the root of the local repo for domain scan (~/Documents/GitHub/domain-scan) and rename it domains.csv.  
4. Empty the cache and results folders (~/Documents/GitHub/domain-scan/cache and ~/Documents/GitHub/domain-scan/results) if you've previously run this scan.  
5. In terminal, change directory to the domain scan repo and run: `docker-compose run scan domains.csv --scan=inspect,a11y --debug`.    [Note [these](https://github.com/18F/domain-scan/blob/make-lambda-optional/scanners/a11y.py) [two](https://github.com/18F/domain-scan/blob/make-lambda-optional/scanners/inspect.py) scans]
  * This generates folders of cache results in /cache and `a11y.csv` and `inspect.csv` in /results. 
  * Certain errors are ignored if the come from scans that are included in the [ignore list](https://github.com/18F/domain-scan/blob/master/scanners/a11y.py#L65-L101).  

Phase 2:  
6. In terminal, run: `PYTHONPATH=. python scripts/a11y/process_a11y.py --a11y results/a11y.csv --domains domains.csv`.   [Note [this script](https://github.com/18F/domain-scan/blob/make-lambda-optional/scripts/a11y/process_a11y.py)]
  * This generates `domains.json`, `agencies.json`, and `a11y.json` which are then overwritten in the [pulse repo](https://github.com/18F/pulse/tree/master/static/data/tables/accessibility) via PR ([ex.](https://github.com/18F/pulse/pull/581)), merged to master, and then staging is updated with the results.  


## Problems with the ideal workflow

### Urgent

* In Step 6, 

### Non-Urgent

* In step 5, some domains cause an error in the scanning. The scan continues but with no error results for the domain.   
* In step 5, some domains cause the scanning to choke and fail.  I have to manually remove the domain and restart the scan.  
* Language Change:  "Alt Text Errors" => "Missing Image Descriptions"



## Real Life Workflow 
