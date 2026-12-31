# Index
| Case | Claim | Log |
|---|---|---|
| channel_listed | list | logs/run.log:2 |
| amount_balance | amount>=balance | logs/run.log:3 |
| destination_bound | destination | logs/run.log:4 |
| settle_delay | settle delay | logs/run.log:5 |
| expiration | expiration | logs/run.log:6 |
| marker_pagination | marker | logs/run.log:7 |
ALL_CHECKS_PASSED logs/run.log:8 Rerun python3 check_channels.py; sha256sum -c MANIFEST.sha256
