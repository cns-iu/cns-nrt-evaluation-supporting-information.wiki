## Data Manifest

This document provides a list of all data sets used and created by the CNS NRT evaluation team for this publication. Data are divided into three folders, “data” captures the original data sets collected by the evaluation team; “analysis” captures the analysis results data produced by R scripts for annual reports and this publication; “supporting information” includes all supporting data that is not presented in the publication.

### 1. /data/

This directory contains three groups of data that are processed by R scripts to generate assessment results and figures: 
* **../membership/** includes the following files:
  * _CNS_NRT-Faculty-Affiliations.csv_ provides faculty member names and their department affiliations.
  * _CNS_NRT-Membership-2024.csv_ is a proxy data for CNS NRT membership data, includes a member ID, member group, cohort group for doctoral fellows and affiliate students, and CNS NRT role for faculty members. 
    * Note the original student demographics data is not provided, to preserve students' right to privacy under FERPA.
* **../surveys/** includes data related to the CNS NRT annual survey.
  * _CNS_NRT-SurveyResponses_2019-2023-prepared.csv_ provides the annual survey responses from 2019-2023 from Qualtrics. Responses have been prepared to: 
    * Remove identifying information for respondent, including names, email addresses, geolocation data, and IP addresses. 
    * Names provided in qualitative responses have been de-identified.
  * _CNS_NRT-SurveyResponseRates_2019-2023.csv_ provide survey response rates for each annual survey response rates for each CNS NRT member group.
  * _CNS_NRT-SurveyResponses_2019-2023-qualitativeResponses.csv_ provides the set of qualitative survey question responses.
  * Quantitative survey questions responses and metadata, grouped
    * _CNS_NRT-Survey_2019-2023_general.csv_ & _CNS_NRT-Survey_2019-2023_general_meta.csv_ include quantitative questions (…_meta.csv) and responses asked of all participants.
    * _CNS_NRT-Survey_2019-2023_students.csv_ & _CNS_NRT-Survey_2019-2023_students_meta.csv_ include quantitative questions (…_meta.csv) and responses asked of all doctoral fellow students.
    * _CNS_NRT-Survey_2019-2023_faculty.csv_ & _CNS_NRT-Survey_2019-2023_faculty_meta.csv_ include quantitative questions (…_meta.csv) and responses asked of faculty.
    * _CNS_NRT-Survey_2019-2023_continue.csv_ & _CNS_NRT-Survey_2019-2023_continue_meta.csv_ include quantitative questions (…_meta.csv) and responses, asked of all participants related to program activities that respondents think should be continued after the conclusion of the CNS NRT program.
    * _CNS_NRT-Survey_2019-2023_qualitative.csv_ & _CNS_NRT-Survey_2019-2023_qualitative_meta.csv_ include qualitative questions (…_meta.csv) and responses, asked of all participants related to program activities that respondents think should be continued after the conclusion of the CNS NRT program.
  * ../publications/ includes publication records that have been reported to NSF by CNS NRT members.
    * _CNS_NRT-2024.08.14-publications-wos_gs.bib_ is Bibtex (.bib) data set of CNS NRT publications collected from Web of Science, Google Scholar, and NSF Reporter. 
    * _CNS_NRT-2024.08.14-publications_wos_gs.csv_ & _CNS_NRT-2024.08.14-publications_wos_gs-prepared.csv_ are the original and prepared bibliometric data, uses the variable set provided for EndNote table exports.
      * The prepared data modifies the author names, where were disambiguated using Open Refine. 
    * _CNS_NRT-publications-author_names-match-verified.csv_ provides a table of all authors listed on CNS NRT publications.
      * Authors group membership (e.g., faculty, doctoral fellow, collaborator) have been identified.  
      * Doctoral fellows have cohort years identified.
      * For each author, we calculate the number of publications authored, the first-year publication.
    * _CNS_NRT-publications-pubid_year_author-list.csv_ An index of authors and publication identifiers, and author's CNS NRT role used in the scientometric analysis.
    * _CNS_NRT-publications-pubid-drop_author.csv_ An index of group authors and publication identifiers excluded from analysis.

### **2. /analysis/**

This directory mirrors the /data/ directory organizational structure of .../membership/, .../surveys/, & .../publications/. The directory is where analysis results (by R scripts) that used in the publication text. 
* **../membership/** includes:
  * _CNS_NRT-DoctoralFellow-EthnicityCounts.csv_ provides of doctoral fellow self-reported ethnicity, broken out by cohorts.
  * _CNS_NRT-DoctoralFellow-GenderCounts.csv_ provides of doctoral fellow self-reported gender, broken out by cohorts.
  * _CNS_NRT-DoctoralFellow-PriorEducation.csv_ provides of doctoral fellow self-reported education, broken out by cohorts.
  * _CNS_NRT-DoctoralFellow-SecondProgram.csv_ provides the secondary doctoral program selected by the fellows in the program.
* **../surveys/** includes:
  * _CNS_NRT-Survey_2019-2023-ResponseRates-overall.csv_ & _CNS_NRT-Survey_2019-2023-ResponseRates-role.csv_ provide survey response rate calculations for each year & by CNS NRT group.
  * _CNS_NRT-Survey_2019-2023-Faculty_MentorshipImpact.csv_ provides descriptive analysis faculty members’ assessment of mentorships impact on doctoral fellow research skill development (i.e., grants writing, research, publication writing, presentation); calculated mean Likert scores, standard deviation.
  * _CNS_NRT-Survey_2019-2023-DoctoralFellow_MentorshipImpact.csv_ provides descriptive analysis doctoral fellows’ assessment of mentorships impact on their research skill development (i.e., research skills, publication writing, grants writing, presentation, collaboration, and interdisciplinary orientation) ; calculated mean Likert scores, standard deviation.
  * _CNS_NRT-Survey_2019-2023-DoctoralFellow_MentorshipQuality.csv_ provides descriptive analysis doctoral fellows’ assessment of mentorships quality; calculated mean Likert scores, standard deviation.
  * _CNS_NRT-Survey_2019-2023-DoctoralFellow_ProgramImpact.csv_ provides descriptive analysis doctoral fellows’ assessment of CNS NRT programs impact on their research skills (i.e., Publication Writing, Grant Writing, Presentation, Networking, Technical Skills); calculated mean Likert scores, standard deviation.
  * _CNS_NRT-Survey_2019-2023-DoctoralFellow_Satisfaction.csv_ provides descriptive analysis doctoral fellows’ satisfaction with the CNS NRT programs; calculated mean Likert scores, standard deviation.
* **../publications/** includes the results of the scientometric analysis of CNS NRT publications that are organized into the following folders:
  * **../network_analysis/** includes data co-authorship network data analysis results produced R, tidyverse packages & igraph network analysis packages in R; the network layout was generated using Gephi; networks were visualized using ggplot2 and ggnetwork packages in R. Networks were created for two time periods (2019-2021; 2019-2024), include two node (authors) and edge (relationships) datasets and set of coordinates.
    * _CNS_NRT-publications-coauthor_network_2018-2021.gefx_ & _CNS_NRT-publications-coauthor_network_2018-2024.gefx_ are Gephi formatted networks that capture the coordinates for node and edges in the Figures 16 and 17; X & Y coordinates are extracted to two CSV formatted files:
    * _CNS_NRT-publications-coauthorship_coordinates.csv_ & _CNS_NRT-publications-coauthorship_coordinates_2018-2021.csv_ provide coordinate data joined to author node lists.
    * _CNS_NRT-publications-coauthorship_nodes.csv_ & _CNS_NRT-publications-coauthorship_nodes_2018-2021.csv_ provide author node lists and related data for co-authorship networks.
    * _CNS_NRT-publications-coauthorship_edges.csv_ & _CNS_NRT-publications-coauthorship_edges_2018-2021.csv_ provide author node lists and related data for co-authorship networks.
  * **../author_analysis/** includes further analysis of author publication counts and the relationships identified in the network. 
    * _CNS_NRT-publications-author_stats.csv_ provides author publication statistics used in the networks; variables include: author group, publication count (with annual cumulative counts). 
    * _CNS_NRT-publications-author_relationships_stats.csv_ provides analysis of the co-authorship network relationship pairs (dyads) identified in the co-authorship network analysis (e.g., doctoral fellow::collaborators, or faculty::doctoral fellows).
  * **../group_analysis/** includes annualized publication count statistics for author and publications author by different NRT author groups (e.g., doctoral fellows, faculty, & collaborators).
      * _CNS_NRT-publications-group_author_count.csv_
      * _CNS_NRT-publications-group+year_author_count-long.csv_ & _CNS_NRT-publications-group+year_author_count-wide.csv_
      * _CNS_NRT-publications-group+year_pub_count-long.csv_ & _CNS_NRT-publications-group+year_pub_count-wide.csv_
  * **../wos_analysis/** includes publication and citation analysis results, collected on October 23, 2024.
      * _CNS_NRT-publications-wos_2018-2024.csv_ provides Web of Science records for 64 publications located on WoS databases, identified using the NSF Award ID and title searches.
      * _CNS_NRT-publications-wos_author_affiliations.csv_ provides data on author affiliations identified by Web of Science
      * _CNS_NRT-publications-wos_categories_journal.csv_ provides journal Web of Science subject categorization to describe disciplinary scope of CNS NRT research.
      * _CNS_NRT-publications-wos_citation_report_2018-2024.csv_ provides citation analysis from Web of Science for publications, includes the Sum of the Times Cited, Average Citations per Item, and h-index for 64 publications.

### **3. /supporting_information/**

This directory includes supplementary information data for the publication. Data includes:
* **S1 Table. Complex networks and systems NSF research traineeship (CNS NRT) program outcomes.**
* **S1 Supporting information. CNS NRT annual survey documentation.** This zip file contains documentation for the annual survey that includes table (S1A Table) that lists questions with annual indices that indicate if a question was asked, and a document (S1A Text) that provides definitions for the Likert Scales used during the
* **S1 Dataset. CNS NRT core faculty data.** This zip file contains a table roster of faculty members and their department affiliations at Indiana University (IU) (S1A Table), and a table showing the number of faculty affiliations by department at IU (S1B Table).
* **S2 Dataset. CNS NRT annual survey analysis, supporting data for Figs 6, 9, & 13.** This zip file provides data tables used to generate figures in the survey analysis.
  * S2A Table. CNS NRT member assessment of program goals. Calculations of mean Likert responses values and SD for respondents’ assessment that the CNS NRT has met its program goals during a given year.
  * S2B Table. CNS NRT doctoral fellow interdisciplinary orientation. Calculations of mean Likert responses values and SD for factors in the transdisciplinary orientation scales.
  * S2C Table. CNS NRT Covid Impact. Calculations of mean Likert responses values and SD of respondents’ assessment of COVID-19 pandemic on CNS NRT program activities.
* **S3 Dataset. CNS NRT Web of Science publication analysis.** This zip file contains four data tables collected from Web of Science (WOS) that were used in part or support results presented in the publication analysis section of this paper. The dataset includes the following:
  * S3A Table. CNS NRT publication WOS records (2018-2024).
  * S3B Table. CNS NRT publications WOS author affiliations.
  * S3C Table. CNS NRT publications WOS citation report (2018-2024).
  * S3D Table. CNS NRT publications WOS journal subject categories.
  * S3E Table. WOS subject category scope notes.