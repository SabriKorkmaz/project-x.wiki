### Functional Requirements

| #  | Description |
| -- | ----------- |
| 1  | Users will be able to login       |
| 2 | Users will be able to sign up           |
| 3  | Users will be able to recover their password       |
|4  | Users can edit their profile information |
| 5  | Users will be able to logout         |
| 6  | Users will be able to search available offers        |
| 7  | Users will be able to create services        |
| 8  | Users will be able to edit their services|
| 9  | Users will have 5 gift credits for the signup |
| 10  | Users will be able to delete their services |
| 11 | Users can filter the search result by providing filter areas like credits date etc.  |
| 12 | The services that users provided will be listed in the user's profile|
| 13 | Users can approve its service attendees        |
| 14  | Users can decline its service attendees        |
| 15 | Users can list their service attendees         |
| 16 | Users will be gathering credits by hours they give service     |
| 17 | Users will lose credits by hours they take service      |
|18	|Users shall search meetups and offerings from the project-x website.                                                |
|FR-7	|Users shall filter search results with type.                                                                        |
|FR-8	|User shall not be able to search a keyword with more than 100 character.                                            |
|FR-10	|Users shall tag scientific documents from PubMed website.                                                           |
|FR-11	|Users shall delete their tag from scientific documents from PubMed website.                                         |
|FR-12	|Users shall enter tag title and tag link in order to tag a document.                                                |
|FR-13	|Users shall be able to cancel tagging before completing it.                                                         |
|       |                                                                                                                    |
|FR-17	|Administrator user shall view all registered users.                                                                 |
|FR-18	|Administrator user shall delete a user.                                                                             |
|FR-19	|Administrator user shall view all offers created by users.                                                          |
|       |                                                                                                                    |
|FR-19	|Administrator user shall view all meetups created by users.                                                         |
|FR-20	|Administrator user shall view activities of other users.                                                            |
|FR-21	|Application shall warn user about not finding a document regarding searched keyword, if there is no document found  |
|FR-22	|Application shall have a tag button below each article                                                              |
|FR-23	|Application shall use Entrez to search and recall documents from Pubmed.                                            |
|FR-24	|Application shall create a log after user tagged a document.                                                        |
|FR-25	|Application shall create a log after user searched a document.                                                      |
|FR-26	|Application shall create a log after user deleted a tag from a document.                                            |
|FR-27	|Application shall retrieve title, abstract, authors, and keyword information for each document from Pubmed.         |
|FR-28	|Application shall allow sign up.                                                                                    |
|FR-29	|Application shall allow login.                                                                                      |
|FR-30	|The search function shall not work case sensitive.                                                                  |
|FR-31	|The search function shall be able to process multi-term words properly.                                             |
|FR-32	|After users sign up to application, it shall be approved by the administrator user.                                 |
|FR-33	|A proof of concept(PoC) shall be prepared with a document set that consists of at least 40.000 document from Pubmed.|
### Non-Functional Requirements
| #  |	Requirement Description |
| -- | ----------- |
|SR-1|	User shall be blocked after 10 invalid password attempt.|
|SR-2|	Users' password shall be stored in database with MD5 hash.|
|SR-3|	Users shall not be able to set a password less than 8 character.|
|SR-4|	Application shall keep personal data properly in accordance with KVKK|
