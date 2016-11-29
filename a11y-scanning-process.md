
This page documents is the current process for a11y scans and what it should be.  It's far from perfect and we intend to streamline it asap, but for now, here it is, warts and all:  

## Ideal Workflow

Phase 1:   
1. Download the domain scan repo locally.  
2. Switch to the `make-lambda-optional` branch.  
3. Copy the [current federal dotgov list](https://github.com/GSA/data/blob/gh-pages/dotgov-domains/current-federal.csv) in the root of the local repo for domain scan (~/Documents/GitHub/domain-scan) and rename it domains.csv.  
4. Empty the cache and results folders (~/Documents/GitHub/domain-scan/cache and ~/Documents/GitHub/domain-scan/results) if you've previously run this scan.  
5. In terminal, change directory to the domain scan repo and run: `docker-compose run scan domains.csv --scan=inspect,a11y --debug`.  
  * This generates folders of cache results in /cache and `a11y.csv` and `inspect.csv` in /results. 
  * Certain errors are ignored if the come from scans that are included in the [ignore list](https://github.com/18F/domain-scan/blob/master/scanners/a11y.py#L65-L101).  

Phase 2:  
6. In terminal, run: `PYTHONPATH=. python scripts/a11y/process_a11y.py --a11y results/a11y.csv --domains domains.csv`.  
  * This generates `domains.json`, `agencies.json`, and `a11y.json` which are then overwritten in the [pulse repo](https://github.com/18F/pulse/tree/master/static/data/tables/accessibility) via PR ([ex.](https://github.com/18F/pulse/pull/581)), merged to master, and then staging is updated with the results.  


## Real Life Workflow 
