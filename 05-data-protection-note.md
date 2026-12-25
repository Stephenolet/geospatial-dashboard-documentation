# Data Protection Note

Version [x.y], [month year]

## 1. Purpose

This note records what personal data the dashboard holds, where, why, and what limits exposure. Review it with your organisation's data protection policy before adding a dataset or sharing any output outside the monitoring team.

## 2. Two kinds of personal data

The system holds personal data in two separate contexts:

1. survey data about households and respondents, shown on the maps;
2. access data about the staff and partners who sign in.

## 3. Survey data

| Dataset | Held on the server | Removed before upload |
| --- | --- | --- |
| Household assessment | Coordinates, household-level indicators, a short record reference | Names, phone numbers, full form or case IDs, free text, photos |
| Post-distribution monitoring | Rounded or reduced-precision coordinates, interview indicators | Names, phone numbers, full-precision coordinates, free text |
| Facilities | Location and type of service points | Staff names and contacts |

The analysis workbooks, which may contain more detail, stay off the web server.

## 4. Access data

The access gate stores the email address, first and last access time and a visit count for each user, so that administrators can see who has used the dashboards. Keep this data only as long as the dashboard is in use, restrict it to administrators, and tell users at sign-in what is recorded.

## 5. Controls

1. Every page and data file sits behind the access gate.
2. HTTPS is enforced.
3. Data files are rebuilt from cleaned data by a script that drops identifiers, and the dropped fields are noted at each refresh.
4. Backups are encrypted and kept off the server.
5. Rollback copies are deleted once a change is stable.

## 6. On every data refresh

Check the new files for names, phone numbers, full IDs and free text before they go live; confirm the coordinate precision agreed for that dataset; and record the refresh in the change log.
