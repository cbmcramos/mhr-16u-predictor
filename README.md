# MHR 16U Rating & Ranking Predictor

Independent rating-change calculator; not affiliated with MYHockey Rankings.

This initial public deployment uses four fictional demonstration teams. No actual MHR rankings, private OneDrive workbook, sharing link, or credentials are published. Obtain written permission from MYHockey before publishing real rankings: https://myhockeyrankings.com/terms.php (section 6).

## GitHub Pages

In Settings > Pages, select Deploy from a branch, main, / (root), and Save. The application requests ./rankings.json on startup and every five minutes while open. A local authorized XLSX import is also available. All predictions are estimates.

## Data format

The feed has category (USA Girls 16U All), date (ISO YYYY-MM-DD), and teams (rank, name, rating, agd, sched, games). The current feed sets demo: true. Only replace it with real rankings after authorization; remove the demo flag when publishing an authorized snapshot. Weekly publishing has not been enabled.
