# On-Demand E-Book System

A Python desktop library where readers share PDF e-books, browse by genre, and save titles for later. A built-in reader opens books inside the app, while daily check-ins earn credits for offline downloads.

## From finding a book to reading it offline

1. **Discover a title.** Enter part of a book name or browse Action/Adventure, Horror, Fantasy, or Romance. Open a result to see its author, summary, rating, and reader comments.
2. **Read or save it.** Select **Read** to scroll through the PDF inside the app. Select **Favourite** to keep the title in a personal list.
3. **Take a copy offline.** Check in to earn download credit. From **Favourite E-Books**, select **Download** and choose where to save the PDF. A completed download uses one credit.
4. **Leave a review.** Give the book a rating from one to five stars and add a comment. The app checks whether the reader has already reviewed that title.

## Reader and administrator features

| Area | Reader | Administrator |
| --- | --- | --- |
| Catalogue | Search, browse, read, and upload a PDF with its title, author, category, and summary. | Use the same library and edit book details, replace a PDF, or remove a title from the catalogue. |
| Personal library | Save favourites, remove them from the list, check in, and download books. | Use the same personal library features. |
| Account and support | Register, sign in, change a username or password, and submit a Help Center question. | Sign in to the administrator home screen and access the catalogue management tools. |

## Screenshots

These desktop captures come from the functional tests in the project report. Select an image to inspect the controls at full size.

| Search results | Book details |
| --- | --- |
| [![Matching titles with a View Details button on each row](assets/screenshots/title-search.png)](assets/screenshots/title-search.png) | [![Book details with the author, summary, rating, and reading and review controls](assets/screenshots/book-details.png)](assets/screenshots/book-details.png) |

| In-app PDF reader | Favourite E-Books |
| --- | --- |
| [![The first page of a book displayed in a scrollable desktop reader](assets/screenshots/pdf-reader.png)](assets/screenshots/pdf-reader.png) | [![A saved title with controls to read, download, delete from favourites, or review it](assets/screenshots/favourite-books.png)](assets/screenshots/favourite-books.png) |

| Reader review | Daily check-in |
| --- | --- |
| [![Review form with a star selector and a comment field](assets/screenshots/book-review.png)](assets/screenshots/book-review.png) | [![Seven-day check-in screen showing the download balance and check-in button](assets/screenshots/daily-check-in.png)](assets/screenshots/daily-check-in.png) |

<details>
<summary>Administrator catalogue editor</summary>

The editor loads the selected title's metadata so an administrator can revise the listing or choose a replacement PDF.

![Administrator editing a selected book's details](assets/screenshots/admin-edit.png)

</details>

## How it works

Tkinter provides the desktop windows. The Python application connects directly to Microsoft SQL Server through `pyodbc`. Each book record holds both the catalogue metadata and the PDF bytes, so the reader and the download action use the same stored copy.

### Frontend flow

```mermaid
flowchart TD
    login["Sign in"] --> home["Home"]
    home --> browse["Browse by genre or search by title"]
    browse --> details["Book details"]
    details --> read["Read the PDF"]
    details --> review["Rate and comment"]
    details -->|Save title| fav["Favourite E-Books"]
    home --> fav
    home --> checkin["Daily check-in for download credit"]
    fav -->|Use one credit| save["Save PDF to this computer"]
    home --> upload["Upload a book"]
    home -->|Administrator| edit["Edit or remove a catalogue title"]
```

### Backend flow

```mermaid
flowchart TD
    app["Python desktop application"] -->|Queries and updates via pyodbc| db[("Microsoft SQL Server")]
    db -->|Account and role| app
    app -->|Upload metadata and PDF bytes| books["Books table in SQL Server"]
    books -->|Selected PDF bytes| reader["PyMuPDF renders pages for Tkinter"]
    books -->|PDF bytes for an approved download| disk["File chosen by the reader"]
    app -->|Save a favourite or review| feedback["UserBookStore and UserBookRating"]
    app -->|Record check-in or update download balance| quota["UserCheckIn"]
    quota -->|Available credit| app
```

Removing a book from a personal list updates that reader's saved entry. Removing a title as an administrator marks the catalogue record inactive, which takes it out of search results for all readers.

## Project and report

- *An On-Demand E-Book Application* has been developed as a 4006CEM Computer Science project at INTI International College Penang in collaboration with Coventry University (12 November **2020**). 
- The report documents the reader and administrator workflows, database design, implementation, and functional tests. It proposes an integrated dictionary so readers could look up unfamiliar words without leaving the reading window.

[Read the final project report (PDF)](https://drive.google.com/file/d/1VyS1x_ZCaSkhK7zeHvmUtMOE0cGEmw4N/view?usp=sharing)

---

Showcase text and flowcharts © 2026 Lau Wan Jing. All rights reserved.
