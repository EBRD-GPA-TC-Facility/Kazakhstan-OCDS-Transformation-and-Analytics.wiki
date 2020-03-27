## Tender stage
---

| Dashboard title     | Main dashboard   | 
| :---                             |:---                | 
|Dashboard purpose/problem statement | Dashboard contains basic KPIs, which reflect the state of play of public procurement in Kazakhstan in statistical terms. |
| List of graphs displayed            | Procuring entities rating, rating of participants, dynamics, procurement methods, lot statuses, procurements rating  | 
| List of KPIs are visualised    | Number of procedures, number of lots, lots value, number of procuring entities, number of bidders, total price reduction, price reduction percentage KPI Methodology](https://github.com/EBRD-GPA-TC-Facility/Kazakhstan-OCDS-Transformation-and-Analytics/blob/master/Documetation%20of%20the%20TC%20Deliverables/20190529_Kazakhstan_KPI_Methodology-%20Public%20Procurement%20Reporting%20Module%20-En.pdf) | 
| List of tables displayed               | None| 
| Filter parameters | Date, procuring entity, lot statuses, number of lots, number of procedures, subject-matter | 
| OCDS data required to produce the dashboard              | * [Information about participants](https://standard.open-contracting.org/latest/en/schema/reference/#parties) * [Tender section](https://standard.open-contracting.org/latest/en/schema/reference/#tender) * [Information about lots](https://extensions.open-contracting.org/en/extensions/lots/v1.1.4/) * [Award section](https://standard.open-contracting.org/latest/en/schema/reference/#award) * [Information on bids submitted](https://extensions.open-contracting.org/en/extensions/bids/v1.1.4/) with additional fields which are not covered by the standard. | 
| Intended user  | professional users, policymakers, the government | 

_Figure 1 Main dashboard_

![](https://github.com/EBRD-GPA-TC-Facility/Kazakhstan-OCDS-Transformation-and-Analytics/blob/master/Figures/Main%20dashboard.png)

----

| Dashboard title     | Call for tender/ Procedure announcement | 
| :---                             |:---                | 
|Dashboard purpose/problem statement |Call for tender dashboard presents the tender notification process and its stages specific for competitive public procurement methods |
| List graphs displayed            | Procedure type rating, items rating, procuring entities rating, distribution of announced lots statuses  | 
| List of KPIs are visualised    | Number of lots published, value of lots published, average time of submission period  * [KPI Methodology](https://github.com/EBRD-GPA-TC-Facility/Kazakhstan-OCDS-Transformation-and-Analytics/blob/master/Documetation%20of%20the%20TC%20Deliverables/20190529_Kazakhstan_KPI_Methodology-%20Public%20Procurement%20Reporting%20Module%20-En.pdf)| 
| List of tables displayed               | None | 
| Filter parameters | Date, procuring entity, lot statuses, number of lots, number of procedures, subject-matter  | 
| OCDS data required to produce the dashboard              | * [Information about participants](https://standard.open-contracting.org/latest/en/schema/reference/#parties) * [Tender section](https://standard.open-contracting.org/latest/en/schema/reference/#tender) * [Information about lots](https://extensions.open-contracting.org/en/extensions/lots/v1.1.4/) * [Information on bids submitted](https://extensions.open-contracting.org/en/extensions/bids/v1.1.4/)| 
| Intended user  | professional users, policymakers, the government | 

_Figure 2 Call for tender/ Procedure announcement_

![](https://github.com/EBRD-GPA-TC-Facility/Kazakhstan-OCDS-Transformation-and-Analytics/blob/master/Figures/Call%20for%20tender%20Procedure%20announcement.png)

---

| Dashboard title     | Competition  | 
| :---                             |:---                | 
|Dashboard purpose/problem statement | Presents information on the level of competition in open tender procedures. It helps understand the competitive selection process and draw conclusions about specific market structure. For instance, detailed information about bidders, such as timing and type of public procurement procedure they participated in. This dashboard also presents public contract distribution by the awarded supplier. |
| List graphs displayed            | Procuring entities rating, rating of participants, items rating, dynamics | 
| List of KPIs are visualised    | Number of lots, average numbers of bids in a lot * [KPI Methodology](https://github.com/EBRD-GPA-TC-Facility/Kazakhstan-OCDS-Transformation-and-Analytics/blob/master/Documetation%20of%20the%20TC%20Deliverables/20190529_Kazakhstan_KPI_Methodology-%20Public%20Procurement%20Reporting%20Module%20-En.pdf) | 
| List of tables displayed               | None | 
| Filter parameters | Buyer name, buyer id, tender name, tender id, tender publication period, ENSTRU classifier, min number of lots, max number of lots, publication date of procedure, year-month of procedure publication, year of publication, class, subclass, group, classifier of departments, state GSW classifier code   | 
| OCDS data required to produce the dashboard              | * [Information about participants](https://standard.open-contracting.org/latest/en/schema/reference/#parties) * [Tender section](https://standard.open-contracting.org/latest/en/schema/reference/#tender) * [Information about lots](https://extensions.open-contracting.org/en/extensions/lots/v1.1.4/) * [Information on bids submitted](https://extensions.open-contracting.org/en/extensions/bids/v1.1.4/) * [Award section](https://standard.open-contracting.org/latest/en/schema/reference/#award) | 
| Intended user  | professional users, policymakers, the government | 

_Figure 3 Competition_

![](https://github.com/EBRD-GPA-TC-Facility/Kazakhstan-OCDS-Transformation-and-Analytics/blob/master/Figures/Competition%20dashboard.png)

----

| Dashboard title     | Non-competitive procedures, Single source procedures | 
| :---                             |:---                | 
|Dashboard purpose/problem statement |Presents information about the direct award of public contracts to suppliers identified by contracting authorities without any competition. |
| List graphs displayed            | Buyers rating, rating of participants, items rating, dynamics, share of non-competitive procedures   | 
| List of KPIs are visualised    | Number of lots, lots value, share of non-competitive lots by number, share of non-competitive lots by value * [KPI Methodology](https://github.com/EBRD-GPA-TC-Facility/Kazakhstan-OCDS-Transformation-and-Analytics/blob/master/Documetation%20of%20the%20TC%20Deliverables/20190529_Kazakhstan_KPI_Methodology-%20Public%20Procurement%20Reporting%20Module%20-En.pdf)| 
| List of tables displayed               | None | 
| Filter parameters | Tender publication Date, Buyer only in non-competitive, bidders only in non-competitive | 
| OCDS data required to produce the dashboard              | * [Information about participants](https://standard.open-contracting.org/latest/en/schema/reference/#parties) * [Tender section](https://standard.open-contracting.org/latest/en/schema/reference/#tender) * [Information about lots](https://extensions.open-contracting.org/en/extensions/lots/v1.1.4/) * [Award section](https://standard.open-contracting.org/latest/en/schema/reference/#award)  * [Contract section](https://standard.open-contracting.org/latest/en/schema/reference/#contract)| 
| Intended user  | professional users, policymakers, the government | 

_Figure 4 Non-competitive procedures, Single source procedures_

![](https://github.com/EBRD-GPA-TC-Facility/Kazakhstan-OCDS-Transformation-and-Analytics/blob/master/Figures/Non-competitive%20procedures%20dashboard.png)

---

| Dashboard title     | Request for clarification dashboard  | 
| :---                             |:---                | 
|Dashboard purpose/problem statement |Presents analytics on the number as well as the statuses of the enquires submitted|
| List of graphs displayed            | Procuring entities rating, procurement methods rating, items rating, rating of the authors of questions, type of response, dynamics| 
| List of KPIs are visualised    | Number of enquiries, average time to answer an enquiry * [KPI Methodology](https://github.com/EBRD-GPA-TC-Facility/Kazakhstan-OCDS-Transformation-and-Analytics/blob/master/Documetation%20of%20the%20TC%20Deliverables/20190529_Kazakhstan_KPI_Methodology-%20Public%20Procurement%20Reporting%20Module%20-En.pdf)| 
| List of tables displayed               | None| 
| Filter parameters | Tender publication date, Enquiry/comment, enquiry/question, number of enquires, min number of questions, max number of questions, class, subclass, group, GSW, publication date of procedure, year-month of procedure publication, year of procedure publication | 
| OCDS data required to produce the dashboard          | * [Information about participants](https://standard.open-contracting.org/latest/en/schema/reference/#parties) * [Tender section](https://standard.open-contracting.org/latest/en/schema/reference/#tender) * [Information about lots](https://extensions.open-contracting.org/en/extensions/lots/v1.1.4/) *[Enquiry extension](https://extensions.open-contracting.org/en/extensions/enquiries/v1.1.4/) with additional fields which are not covered by the standard | 
| Intended user  | professional users, policymakers, the government | 

_Figure 5 Request for clarification dashboard_

![](https://github.com/EBRD-GPA-TC-Facility/Kazakhstan-OCDS-Transformation-and-Analytics/blob/master/Figures/Request%20for%20clarification%20dashboard.png)

---

| Dashboard title     | Prequalification dashboard  | 
| :---                             |:---                | 
|Dashboard purpose/problem statement |Prequalification dashboard enables the review of the efficiency of the conducted prequalification processes in Kazakhstan.|
| List of graphs displayed            | Prequalification results, bids failed prequalification, awarded bids which failed prequalification and then, were corrected, awarded bids which passed prequalification from the first attempt| 
| List of KPIs are visualised    | Number of repeated procedures, number of repeated lots, average number of repeated lots per procedure * [KPI Methodology](https://github.com/EBRD-GPA-TC-Facility/Kazakhstan-OCDS-Transformation-and-Analytics/blob/master/Documetation%20of%20the%20TC%20Deliverables/20190529_Kazakhstan_KPI_Methodology-%20Public%20Procurement%20Reporting%20Module%20-En.pdf)| 
| List of tables displayed               | None| 
| Filter parameters | Buyer name, bidder/tenderer name, tender publication date, buyer id, bidder/tenderer name, ENSTRU classifier, tender id | 
| OCDS data required to produce the dashboard          | * [Information about participants](https://standard.open-contracting.org/latest/en/schema/reference/#parties) * [Tender section](https://standard.open-contracting.org/latest/en/schema/reference/#tender) * [Information about lots](https://extensions.open-contracting.org/en/extensions/lots/v1.1.4/) * [Information on bids submitted](https://extensions.open-contracting.org/en/extensions/bids/v1.1.4/) * [Award section](https://standard.open-contracting.org/latest/en/schema/reference/#award) with additional fields for prequalification information | 
| Intended user  | professional users, policymakers, the government | 

_Figure 6 Prequalification_

![](https://github.com/EBRD-GPA-TC-Facility/Kazakhstan-OCDS-Transformation-and-Analytics/blob/master/Figures/Prequalification%20dashboard.png)

---

| Dashboard title     | Awardee/Winner selection  | 
| :---                             |:---                | 
|Dashboard purpose/problem statement |Awardee/Winner selection dashboard presents information about the evaluation process in public tenders. This dashboard provides the number of disqualified bidders and rejected technical proposals and duration of evaluation to help evaluate the efficiency of the awarding process.|
| List of graphs displayed            | Buyer rating, rating of bidders, dynamics, items rating | 
| List of KPIs are visualised    | Number of awards, number of lots with selected supplier, value of lots with selected supplier * [KPI Methodology](https://github.com/EBRD-GPA-TC-Facility/Kazakhstan-OCDS-Transformation-and-Analytics/blob/master/Documetation%20of%20the%20TC%20Deliverables/20190529_Kazakhstan_KPI_Methodology-%20Public%20Procurement%20Reporting%20Module%20-En.pdf)| 
| List of tables displayed               | None| 
| Filter parameters | Tender publication date, number of lots, value of lots, Number of winner selection/ awards| 
| OCDS data required to produce the dashboard          | * [Information about participants](https://standard.open-contracting.org/latest/en/schema/reference/#parties) * [Tender section](https://standard.open-contracting.org/latest/en/schema/reference/#tender) * [Information about lots](https://extensions.open-contracting.org/en/extensions/lots/v1.1.4/) * [Information on bids submitted](https://extensions.open-contracting.org/en/extensions/bids/v1.1.4/) * [Award section](https://standard.open-contracting.org/latest/en/schema/reference/#award) * [Contract section](https://standard.open-contracting.org/latest/en/schema/reference/#contract) | 
| Intended user  | professional users, policymakers, the government | 

_Figure 7 Awardee/Winner selection_

![](https://github.com/EBRD-GPA-TC-Facility/Kazakhstan-OCDS-Transformation-and-Analytics/blob/master/Figures/AwardeeWinner%20selection%20dashboard.png)

---

| Dashboard title     | Dumping dashboard  | 
| :---                             |:---                | 
|Dashboard purpose/problem statement |Dumping dashboard presents information on dumping tendencies in public procurement in Kazakhstan. This dashboard depicts statistical information about anti-competitive behaviour of bidders were awarded bids’ prices below market value to drive out competition.|
| List of graphs displayed            | Buyer rating, bidder rating, items rating, dynamics | 
| List of KPIs are visualised    | Total price reduction, margin of dumping, normal price reduction, margin of dumping percentage  * [KPI Methodology](https://github.com/EBRD-GPA-TC-Facility/Kazakhstan-OCDS-Transformation-and-Analytics/blob/master/Documetation%20of%20the%20TC%20Deliverables/20190529_Kazakhstan_KPI_Methodology-%20Public%20Procurement%20Reporting%20Module%20-En.pdf)| 
| List of tables displayed               | None| 
| Filter parameters | Tender publication date | 
| OCDS data required to produce the dashboard          | * [Information about participants](https://standard.open-contracting.org/latest/en/schema/reference/#parties) * [Tender section](https://standard.open-contracting.org/latest/en/schema/reference/#tender) * [Information about lots](https://extensions.open-contracting.org/en/extensions/lots/v1.1.4/) * [Information on bids submitted](https://extensions.open-contracting.org/en/extensions/bids/v1.1.4/) * [Award section](https://standard.open-contracting.org/latest/en/schema/reference/#award) with additional fields which are not covered by the standard | 
| Intended user  | professional users, policymakers, the government | 

_Figure 8 Dumping_

![](https://github.com/EBRD-GPA-TC-Facility/Kazakhstan-OCDS-Transformation-and-Analytics/blob/master/Figures/Dumping%20dashboard.png)

---

| Dashboard title     | Non-price criteria evaluation   | 
| :---                             |:---                | 
|Dashboard purpose/problem statement |Non-price criteria dashboard allows examining the types of the applied non-price criteria in public procurement in Kazakhstan.|
| List of graphs displayed            | Buyers rating, bidders rating, non-price criteria rating, procurement method rating, items rating. | 
| List of KPIs are visualised    | Total adjustment value, average adjustment value, average adjustment percentage  * [KPI Methodology](https://github.com/EBRD-GPA-TC-Facility/Kazakhstan-OCDS-Transformation-and-Analytics/blob/master/Documetation%20of%20the%20TC%20Deliverables/20190529_Kazakhstan_KPI_Methodology-%20Public%20Procurement%20Reporting%20Module%20-En.pdf)| 
| List of tables displayed               | None| 
| Filter parameters | Tender publication date, total adjustment value, average adjustment value, average adjustment percentage  | 
| OCDS data required to produce the dashboard          | * [Information about participants](https://standard.open-contracting.org/latest/en/schema/reference/#parties) * [Tender section](https://standard.open-contracting.org/latest/en/schema/reference/#tender) * [Information about lots](https://extensions.open-contracting.org/en/extensions/lots/v1.1.4/) * [Information on bids submitted](https://extensions.open-contracting.org/en/extensions/bids/v1.1.4/) * [Award section](https://standard.open-contracting.org/latest/en/schema/reference/#award) with additional fields which are not covered by the standard | 
| Intended user  | professional users, policymakers, the government | 

_Figure 9 Non-price criteria evaluation_

![](https://github.com/EBRD-GPA-TC-Facility/Kazakhstan-OCDS-Transformation-and-Analytics/blob/master/Figures/Non-price%20criteria%20evaluation%20dashboard.png)

---

| Dashboard title     | Complaints  | 
| :---                             |:---                | 
|Dashboard purpose/problem statement |Complaints dashboard allows for an analysis of the nature of complaint statutes and its type, while also allowing the examination of the correlation between submitted complaints and groups of the purchased procurements.|
| List of graphs displayed            | Procuring method rating, buyers rating, complaints rating, items rating, complaint status, the reason for complaint | 
| List of KPIs are visualised    | Number of complaints, average length of time to start the review, average length of time to review a complaint, average length of time for processing a complaint.   * [KPI Methodology](https://github.com/EBRD-GPA-TC-Facility/Kazakhstan-OCDS-Transformation-and-Analytics/blob/master/Documetation%20of%20the%20TC%20Deliverables/20190529_Kazakhstan_KPI_Methodology-%20Public%20Procurement%20Reporting%20Module%20-En.pdf)| 
| List of tables displayed               | None| 
| Filter parameters | Tender publication date, number of complaints, min number of complaints, max number of complaints, class, subclass, group, classifier, GSW | 
| OCDS data required to produce the dashboard          | * [Information about participants](https://standard.open-contracting.org/latest/en/schema/reference/#parties) * [Tender section](https://standard.open-contracting.org/latest/en/schema/reference/#tender) * [Information about lots](https://extensions.open-contracting.org/en/extensions/lots/v1.1.4/) * [Information on bids submitted](https://extensions.open-contracting.org/en/extensions/bids/v1.1.4/) * [Award section](https://standard.open-contracting.org/latest/en/schema/reference/#award) * [Information on complaints](https://github.com/open-contracting/standard/issues/205) with additional fields which are not covered by the standard | 
| Intended user  | professional users, policymakers, the government | 

_Figure 10 Complaints_

![](https://github.com/EBRD-GPA-TC-Facility/Kazakhstan-OCDS-Transformation-and-Analytics/blob/master/Figures/Complaints%20dashboard.png)

