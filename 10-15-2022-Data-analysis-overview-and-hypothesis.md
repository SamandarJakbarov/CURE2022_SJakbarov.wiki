## Research Aim : 
Understand the evolution from 1995 to 2022 of database creations and discontinuations.

## Research questions: 

1. What is the evolution over time of the number of new databases published each year?

**Hypothesis** :  IT IS BELIEVED THAT, AS TECHNOLOGY ADVANCES AND BECOMES MORE ACCESSIBLE, THE NUMBER OF RESEARCH PROJECTS WILL INCREASE AND CORRESPONDINGLY THE NUMBER OF PUBLICATIONS OF AFOREMENTIONED RESEARCH.

**Methods** : TO CONFIRM/DISPROVE THE HYPOTHESIS, THE TEAM SEPARATED THE THE PUBLICATIONS BY YEAR AND TALLIED THE NUMBER OF PUBLICATIONS

**Potential visualizations**: Line plot
                              

2. What is the evolution over time of the number of databases discontinued each year?

**Hypothesis** : The proportion of databases that are discounted decreased.

**Methods** : As given in Excel, we can see that only 845 databases were discounted from 2282 databases, which means that 1437 still available  

**Potential visualizations**: Pie plot 

3. NAR requires published databases to be maintained for at least 5 years after publication. For databases that are currently discontinued, how long did these databases were available?

**Hypothesis** : 51 databases were available for only a few months, but year by year number of available years almost increased,  more than 60% of 2282 entries are still available, which means their available years are in general 1-26 years and continues still 

**Methods** : We counted how many databases and how many years they were available from 1995-2022

**Potential visualizations**: Bar plot 

## Dataset description:

2282 entries (1 entry per database). Excluded the Databases never online and the Databases never archived in Wayback Machine.

## Variables included:
- db_id : Unique identifier for the database in JL_DB dataset
- resource_name : Name of the database
- first_publication : Date of the first article publication of the database
- available_2022 : TRUE if the database is available online in 2022, FALSE if not
- last_accessible_year : If the database is not accessible in 2022, date of the last accessible year archived in the wayback machine
