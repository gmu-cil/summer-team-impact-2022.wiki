# P1: 5 Most Important Pages

### 1. HOME: 
[Home (before Log In).pdf](https://github.com/gmu-cil/summer-team-impact-2022/files/9215764/Home.before.Log.In.pdf)

 -- The first page users see when coming to the website. [In progress for page] [Joel]
 --!! (DESIGN LAST UPDATED: 07/25/22 12:00PM - BAILEY)

- **[High]** On the home page, all users can see the text about the website and movement itself, and an image of the movement timeline.[in-progress] -- Design team

- **[High]** On the home page, all users can switch the website content between English and Chinese. (The default is English) **[Done, need double check after additional contents are there]** -- JOEL

- **[High]** On the home page, all users can log in or sign up. **[Done]** -- JOEL

- **[High]** On the home page, all users can use a search bar that searches the archive and can be redirected to the main browse search page. **[Done]** -Yule 

- **[High]** On the home page, all users can click the about to see the description of this movement. **[Done]** --JOEL

- **[High]** On the home page, all users can click browse to browse the archive files. **[Done]** -- JOEL

- **[Medium]** On the home page, all users can view 3 out of 15 featured "rightists" files (the three should be randomly generated from the 15) -- the featured "rightists" can be tagged in the database by including the "featured" field. **[Not started]**

- Chinese version of Home page [In-progress] --Yule

### 2. BROWSE COLLECTIONS (previously called Archive): 
[Browse Collections.pdf](https://github.com/gmu-cil/summer-team-impact-2022/files/9183205/Browse.Collections_V9.pdf)
 -- The search page contains "Rightist" files in our database and user contributions added by the public. -- [Done]
 --!! (DESIGN LAST UPDATED: 07/25/22 12:45PM - Kristie)

- **[High]** On the Browse Collections page, all users can use the main search bar to search for name and description. A drop-down on the search bar is also provided to search "All Fields, Name, Description". **[Done]** --Yule

- **[High]** On the Browse Collections page, all users can use page filters to view search results in the "List" or "Grid" view while being able to view a certain amount of results per page (30, 60, 90). This filter section is automatically generated once an input is selected. "List" and "30" results are the default input. **[Done]** --Yule

- **[High]** On the Browse Collections page, all users can use the filter panel to help narrow down search results and find specific keywords/categories (name, ethnic group, occupation, rightist year, gender, status). All filter selections are auto-generated. A "Clear Filter" button is also provided in the filter panel to reset their filter selections.**[Done]** --Yule

- **[High]** On the Browse Collections page, the archive is organized in alphabetical order. The default page shows the total files submitted in the web archive (Example: "Search Results: 41,240"). Each alphabet page shows total results in accordance with their letter. "All" shows the results of each alphabet altogether. **[Done]** --Yule

- **[High]** Interaction between different browse components (Pagination, view mode, result per page, letter buttons, etc.) to correctly show how many files are being displayed on each page. **[Done]** --Yule

- **[High]** Improve the accuracy of search results by tuning the DB queries. **[Not started]**

- **[Medium]** Apply the final design. **[Done]** --Yule

- Chinese version of Browse Page **[Done]** -- Yule

- Enable searching and filtering in Chinese **[In-progress]** --Yule

### 3. "RIGHTIST" FILE:
[Rightist File.pdf](https://github.com/gmu-cil/summer-team-impact-2022/files/9183218/Rightist.File_V9.pdf) | [Rightist File_Overlays.pdf](https://github.com/gmu-cil/summer-team-impact-2022/files/9183221/Rightist.File_Overlays.pdf)
 -- File is the template that is populated by individual rightist (we add) and contributions added by the public.
  --!! (DESIGN LAST UPDATED: 07/25/22 12:45PM - Kristie)

- **[High]** On the "Rightist" File page, all users can see the detailed information and description of per "rights". The "Details" section includes Full Name, Gender, Chinese Ethnic Group, Profession, "Rightist" year, Year of Birth, Status, and Year of Death. Whereas "Description" includes the paragraph version of the Detail information about the Rightist. The "Biography" section is also included based on the database documents we have that were written about the person. [Done] -- Yule (Need check again)

- **[High]** "Additional Files" contains file formats such as memoirs, books, and bibliographies. Each file has its own individual drop-down section containing a preview of its content (1000 characters max) with a download link at the bottom of the drop-down to view more. [Done] --Yule

- **[High]** On the "Rightist" File page (Admin view), the admin user can "modify" and "delete" the archive file. The "Modify file" button can add/make changes to the existing data whereas the "Delete" button can delete the file made by Admin. The delete button will show a pop-up overlay that states: "Are you sure you want to delete "File Name"?" as it also contains the "Delete" and "Cancel" buttons. The share button is also included next to these buttons. [In progress] -- An

- **[High]** On the "Rightist" File page (User view), the non-admin user can "request to modify" the archive file. The button shows a modification form that allows users to explain what should be added/updated. A "?" button is shown next to the "request to modify" button to represent the purpose of the "Request to Modify" button. The share button is also included next to these buttons. **[Done]** -- Weilon

- **[Medium]** A share button is included for both Admin and User view which allows users to copy URL or download pdf. It is located on the right side of the page with other small buttons. [Done] -- Yule

- **[Medium]** A mini gallery is included in the files page based on what we have in our data or when users uploads an image in a Rightist's file through the Pubic Contribution page. [Not started(TBD)]

- **[Medium]** A profile image of the Rightist (if any) and full name is provided at the top of the page. [Done] --Yule (Need check later)
 
- **[High]** Memoir page bugs **[in-progress]** -- Yule (related to Admin functions and DB structure)
  - First/Last names are not correctly placed in the DB. [Done] -- Yule (Need check again after Db is fully done)
  - Need to check the mapping on Education [Done] --Yule (Need check again after Db is fully done)
  - Description: Year is not showing up, the first letter is cut off for the description.

- Apply the final design. [In-progress] --Yule

- Chinese version of the profile page. [In-progress] --Yule


### 4. PUBLIC CONTRIBUTIONS:
[Public Contributions accepted.pdf](https://github.com/gmu-cil/summer-team-impact-2022/files/9182699/Public.Contributions.accepted.pdf)  |
[Public Contributions new.pdf](https://github.com/gmu-cil/summer-team-impact-2022/files/9182700/Public.Contributions.new.pdf)  |
[Public Contributions rejected.pdf](https://github.com/gmu-cil/summer-team-impact-2022/files/9182703/Public.Contributions.rejected.pdf)  |
[Public Contributions - Read More (Rightist File popup).pdf](https://github.com/gmu-cil/summer-team-impact-2022/files/9182709/Public.Contributions.-.Read.More.Rightist.File.popup.pdf)

  -- Public Contributions is the admin view of two types of requests: Upload request (new file) and Modification request (edit file), that a public user can submit a form for

 --!! (DESIGN LAST UPDATED: 07/25/22 12:00PM - BAILEY)

- **[High]** The design team needs to tune the Public Contribution pages and pop-up menus (e.g., icons), so they are not confusing. [in-progress] -- Design Team

- **[High]** On the Public Contributions page, the admin user can see all public contributions (New, Accepted, Rejected). **[Done]** -- An

- **[High]** On the Public Contributions page, the admin user can edit (some errors here), accept and delete the new public contribution. **[in-progress]** -- An

- **[High]** On the Public Contributions page, Admin can select "read more" on any file and it should show the full file info and give the user the ability to edit, accept, or reject. **[Done]** -- An

- **[High]** On the Public Contributions page, the three views are New, Accepted, and Rejected. The default view is "new". **[Done]** -- An

- **[High]** On the Public Contributions page, if a file is accepted, the creator (user) will be notified via EMAIL and also the file will be placed in two different locations: 1. The Database 2. The Accepted view on the Public Contributions page. If a file is rejected, the creator (user) will be notified via EMAIL, and it will be moved to the Rejected view on the Public Contributions page. **[in-progress]** -- An


### 5. REQUEST FORM
- **[A]** New "Rightist" Contribution (previously called upload) PUBLIC USER: 
[[Final USER] ACCOUNT NEW RIGHTIST CONTRIBUTION.pdf](https://github.com/gmu-cil/summer-team-impact-2022/files/9182732/Final.USER.ACCOUNT.NEW.RIGHTIST.CONTRIBUTION.pdf)


 --!! (DESIGN LAST UPDATED: 07/25/22 12:00PM - BAILEY)

  -- Request consists of the 2 forms:  upload and modify that public users use to contribute to the site

- **[High]** On the Request Form page, non-admin users can upload a new contribution through a form. **[Done]** -- Weilon

- **[High]** On the memoir ("rightist") page, there's a button to make a modification request: non-admin users can submit a blank form to make any request to modify/delete the data. [In progress] -- Weilon

- **[High]** After submitting the modification request, there will be a pop-up message thanking him/her. This design is somewhere in the Github [DONE] -- Weilon

- **[High]** When there is a modification request, admin users are automatically notified through email. The email should include the ID number of the record. [DONE] -- Weilon

- Chinese version of Request Form [Done] --Yule

- **[B]**. New "Rightist" Contribution (previously called upload) ADMIN VIEW:
[[Final ADMIN] ACCOUNT NEW RIGHTIST CONTRIBUTION.pdf](https://github.com/gmu-cil/summer-team-impact-2022/files/9182743/Final.ADMIN.ACCOUNT.NEW.RIGHTIST.CONTRIBUTION.pdf)
[[ADMIN] ACCOUNT NEW RIGHTIST CONTRIBUTION - No Additional Files.pdf](https://github.com/gmu-cil/summer-team-impact-2022/files/9182744/ADMIN.ACCOUNT.NEW.RIGHTIST.CONTRIBUTION.-.No.Additional.Files.pdf)

 --!! (DESIGN LAST UPDATED: 07/25/22 12:00PM - BAILEY)

- **[C]**. 1. UPLOAD IMAGE Form ADMIN Via Account
[ADMIN view of Account gallery upload.pdf](https://github.com/gmu-cil/summer-team-impact-2022/files/9182796/ADMIN.view.of.Account.gallery.upload.pdf)
 --!! (DESIGN LAST UPDATED: 07/25/22 12:00PM - BAILEY)

- **[C]**. 2. UPLOAD IMAGE Form ADMIN Via Gallery


- **[D]**. REQUEST FORM MODIFICATION (Public user): 
[Modification Request form to Update Victims File Overlay.pdf](https://github.com/gmu-cil/summer-team-impact-2022/files/9182843/Modification.Request.form.to.Update.Victims.File.Overlay.pdf)  |
[Modification Request Form (Example).pdf](https://github.com/gmu-cil/summer-team-impact-2022/files/9182855/Modification.Request.Form.Example.pdf)  |
[modification request greeting.pdf](https://github.com/gmu-cil/summer-team-impact-2022/files/9182866/modification.request.greeting.pdf)  |
[ADMIN view of Account gallery upload.pdf](https://github.com/gmu-cil/summer-team-impact-2022/files/9182867/ADMIN.view.of.Account.gallery.upload.pdf)  |
[Modification Request Form (Example - filled in).pdf](https://github.com/gmu-cil/summer-team-impact-2022/files/9182869/Modification.Request.Form.Example.-.filled.in.pdf)  |
[Modification Request Form (Example) - 2.pdf](https://github.com/gmu-cil/summer-team-impact-2022/files/9182836/Modification.Request.Form.Example.-.2.pdf)

 --!! (DESIGN LAST UPDATED: 07/25/22 12:00PM - BAILEY)


# P2: Second 5 Priority pages

### 1. ACCOUNT: (User)
[USER view of Account HOME.pdf](https://github.com/gmu-cil/summer-team-impact-2022/files/9183135/USER.view.of.Account.HOME.pdf)
 --!! (DESIGN LAST UPDATED: 07/25/22 12:00 PM - BAILEY)

Account: (Admin)
[ADMIN view of Account new – REVISED 1.40 pm – 3.pdf](https://github.com/gmu-cil/summer-team-impact-2022/files/9183150/ADMIN.view.of.Account.new.REVISED.1.40.pm.3.pdf)   | 
[ADMIN view of Account gallery upload.pdf](https://github.com/gmu-cil/summer-team-impact-2022/files/9183163/ADMIN.view.of.Account.gallery.upload.pdf)

 --!! (DESIGN LAST UPDATED: 07/25/22 12:00 PM - BAILEY)

- **[Log out]**
[Log out with visual background.pdf](https://github.com/gmu-cil/summer-team-impact-2022/files/9183134/Log.out.with.visual.background.pdf)
[Log out overlay.pdf](https://github.com/gmu-cil/summer-team-impact-2022/files/9144356/Log.out.overlay.pdf) | 
 --!! (DESIGN LAST UPDATED: 07/25/22 12:00 PM - BAILEY)

- **[High]** On the Account page, users with an account can edit account, request uploads, and log out. **[almost done, in-progress]** -- JOEL

- **[High]** On the Account page, if users with an account have made contributions, they can see past contributions and can request to delete. **[Done]** -- Weilon

- Chinese version of Account Page [Done] --Yule

### 2. PROJECT OVERVIEW:
[Project Overview.pdf](https://github.com/gmu-cil/summer-team-impact-2022/files/9183075/Project.Overview.pdf)
 **
 --!! (DESIGN LAST UPDATED: 07/25/22 12:00PM - BAILEY)

- **[High]** On the Project Overview page, all users can see the text about this project and about the results of our research/data found. [Page is DONE, just need to insert data] WEILON

- **[High]** On the Project Overview page, data will be displayed in the form of graphs(that populate in real-time). **[Display the graph is DONE, just need complete data]** -- WEILON/AN

- **[High]** The Project Overview page can be accessed through the 1st tier nav bar "About" dropdown, or from the button at the bottom of the "About" page (about movement) **[COMPLETE]** -- JOEL/WEILON


### 3. EDIT ACCOUNT:
- **[A]** USER VIEW: 
[USER view of edit Account new.pdf](https://github.com/gmu-cil/summer-team-impact-2022/files/9183065/USER.view.of.edit.Account.new.pdf)

- **[B]** ADMIN VIEW: 
[ADMIN view of EDIT Account new.pdf](https://github.com/gmu-cil/summer-team-impact-2022/files/9183064/ADMIN.view.of.EDIT.Account.new.pdf)

--!! (DESIGN LAST UPDATED: 07/25/22 12:00PM - BAILEY)

- **[High]** On the edit account page, all users with an account can edit their name, gender, email, and password.**[COMPLETE]** -- JOEL

- **[High]** The edit account page is accessed through the account page. **[COMPLETE]** -- JOEL

--Chinese version of Edit page [Done] --Yule


### 4. MODIFY "RIGHTIST" FILE - ADMIN EDIT:
[Rightist File_Modify File.pdf](https://github.com/gmu-cil/summer-team-impact-2022/files/9183226/Rightist.File_Modify.File.pdf) -- This page is shown when Admin wants to modify a victim's file when accessing it through the Collection pages.
  --!! (DESIGN LAST UPDATED: 07/25/22 12:45PM - Kristie

- **[High]** On the "Modify File" page, the admin user has the ability to update the victim details or add additional files related to the victim (memoir, books, images, etc). 

- **[High]** Once Admin submits the new changes, it updates the "Rightist" file page.


### 5. GALLERY:
- **[A]** Gallery
[Browse Gallery.pdf](https://github.com/gmu-cil/summer-team-impact-2022/files/9183229/Browse.Gallery_V4.pdf) | [Gallery: Manage&Upload Image.pdf](https://github.com/gmu-cil/summer-team-impact-2022/files/9183247/Browse.Gallery.-.Manage.Upload.Image.pdf) -- This page will contain images from both our own data/research and outside sources uploaded by users through Public Contribution (Victim's page).
  --!! (DESIGN LAST UPDATED: 07/25/22 12:45PM - Kristie)

- **[High]** The Browse Gallery page is only accessed through the 1st tier Navbar under the "Browse" dropdown.

- **[High]** On the Gallery page, a search bar is provided for users to search for images based on keywords from Title, Description, and source.

- **[High]** For each image, a "Learn More" overlay is shown when an image hovers with a mouse. When an image is selected, each image includes a Title, Description, and Source link (if a source is available) at the bottom of the image.

- **[High]** On the Gallery page, default album names are provided underneath the search bar (ALL, Camps, Media, People Other).

- **[High]** On the Gallery page (Admin view), "Manage Gallery" Button is provided on top of Gallery grid. Admin can view full gallery and upload images openly to different categories, such as camps, media, people, etc.

-- Chinese version of Gallery page [Done] --Yule

- **[B]** Upload Gallery Image popup
[Gallery upload ADMIN view.pdf](https://github.com/gmu-cil/summer-team-impact-2022/files/9183043/Gallery.upload.ADMIN.view.pdf)  | 
[Gallery upload ADMIN view EXAMPLE 2 uploads.pdf](https://github.com/gmu-cil/summer-team-impact-2022/files/9183048/Gallery.upload.ADMIN.view.EXAMPLE.2.uploads.pdf)
 --!! (DESIGN LAST UPDATED: 07/25/22 12:00 PM


# P3: Other pages

### 1. Repository:
[Preface Repositories.pdf](https://github.com/gmu-cil/summer-team-impact-2022/files/9182981/Preface.Repositories.pdf)  | 
[Publication Notes Repositories.pdf](https://github.com/gmu-cil/summer-team-impact-2022/files/9182983/Publication.Notes.Repositories.pdf)  | 
[Forward Repositories.pdf](https://github.com/gmu-cil/summer-team-impact-2022/files/9182988/Forward.Repositories.pdf)  | 
[Appendix Repositories.pdf](https://github.com/gmu-cil/summer-team-impact-2022/files/9182987/Appendix.Repositories.pdf)

-- This page contains files that were included in our "translated-file" folder which includes: Forward, Publication Notes, Appendix, and Preface.
  --!! (DESIGN LAST UPDATED: 07/25/22 12:00 PM - Designed by Bailey, Wiki written by Kristie)

- **[Medium]** The Repository page contains a total of four section tabs at the top of the page which includes (in order): Forward, Publication Notes, Appendix, and Preface. [Done] -- Yule

- **[Medium]** The "Forward" section includes one file "A large dictionary of the names of the victims in 1957". The title/pdf view is included on the left column titled "Forward" whereas a download button is provided on the right column titled "Download". [Done] --Yule

- **[Medium]** The "Publication Notes" section is a "Read-only" page that shows HTML content about the "Imprint" document. [Done] --Yule

- **[Medium]** The "Appendix" section has a total of 31 (?) files all displayed on one page. The title/pdf view is included on the left column titled "Appendix" whereas a download button is provided on the right column titled "Download". [Done] --Yule

- **[Medium]** The "Preface" section has a total of 15 files all displayed on one page. The title/pdf view is included on the left column titled "Preface" whereas a download button is provided on the right column titled "Download". [Done] --Yule

- Chinese version of this page with listed functions above.  [Done] --Yule

- Apply final design [Done] -- Bailey

- Apply final code design [Done] -- Yule


### 2. Resource: 

[Resources – 1.pdf](https://github.com/gmu-cil/summer-team-impact-2022/files/9182993/Resources.1.pdf)

- **[Low]** Include real content of hyperlinks for public users to click on


### 3. About Movement: 

[About – 1.pdf](https://github.com/gmu-cil/summer-team-impact-2022/files/9215781/About.1.pdf)
- **[Low]** Include static content of movement and timeline image


### 4. Terms & Condition + FAQ:

[Terms&Conditions_FAQ.pdf](https://github.com/gmu-cil/summer-team-impact-2022/files/9252744/Terms.Conditions_FAQ.pdf)

- **[Low]** Static text for both "Terms & Condition" and "FAQ" page.




# Reference

##### DROP DOWNS (THEY HAVE CHANGED!!):
- **[About]** 
[About Drop Down.pdf](https://github.com/gmu-cil/summer-team-impact-2022/files/9144516/About.Drop.Down.pdf)

- **[Account (PUBLIC USER)]** 
[Account Drop Down.pdf](https://github.com/gmu-cil/summer-team-impact-2022/files/9182997/Account.Drop.Down.pdf)

- **[Account (ADMIN USER)]** 
[Account Drop Down ADMIN.pdf](https://github.com/gmu-cil/summer-team-impact-2022/files/9183000/Account.Drop.Down.ADMIN.pdf)

- **[BROWSE]**
[Browse Drop Down.pdf](https://github.com/gmu-cil/summer-team-impact-2022/files/9144529/Browse.Drop.Down.pdf)

##### Homepage: 
[Home (before Log In).pdf](https://github.com/gmu-cil/summer-team-impact-2022/files/9183571/Home.before.Log.In.pdf)


##### About Section: 
[Project Overview.pdf](https://github.com/gmu-cil/summer-team-impact-2022/files/9183547/Project.Overview.pdf)  | 
[About – 1.pdf](https://github.com/gmu-cil/summer-team-impact-2022/files/9215789/About.1.pdf)

| 
[About Drop Down.pdf](https://github.com/gmu-cil/summer-team-impact-2022/files/9183565/About.Drop.Down.pdf)  | .... not in drop down : 
[About Team.pdf](https://github.com/gmu-cil/summer-team-impact-2022/files/9183569/About.Team.pdf) | 
[About Team Image Overlay.pdf](https://github.com/gmu-cil/summer-team-impact-2022/files/9183570/About.Team.Image.Overlay.pdf)


##### Browse Section (Collections, "Rightist" File (+ Overlays & Modify File), Gallery):
[Browse Collections.pdf](https://github.com/gmu-cil/summer-team-impact-2022/files/9183254/Browse.Collections_V9.pdf) | [Rightist File.pdf](https://github.com/gmu-cil/summer-team-impact-2022/files/9183269/Rightist.File_V9.pdf) | [Rightist File_Overlays.pdf](https://github.com/gmu-cil/summer-team-impact-2022/files/9183270/Rightist.File_Overlays.pdf) | [Rightist File_Modify File.pdf](https://github.com/gmu-cil/summer-team-impact-2022/files/9183272/Rightist.File_Modify.File.pdf) | [Browse Gallery.pdf](https://github.com/gmu-cil/summer-team-impact-2022/files/9183274/Browse.Gallery_V4.pdf) | [Browse Gallery - Upload Image.pdf](https://github.com/gmu-cil/summer-team-impact-2022/files/9183275/Browse.Gallery.-.Manage.Upload.Image.pdf)

##### Browse Section (Repository): 
[Archive Repositories (All 4 Sections).pdf](https://github.com/gmu-cil/summer-team-impact-2022/files/9169957/Archive.Repositories.All.pdf)

##### Account Login: 
[Login:Sign-up:Forget PW.pdf](https://github.com/gmu-cil/summer-team-impact-2022/files/9004829/Login.Sign-up.Forget.PW.pdf) | [Log out overlay.pdf](https://github.com/gmu-cil/summer-team-impact-2022/files/9004641/Log.out.overlay.pdf) | [Log out with visual background.pdf](https://github.com/gmu-cil/summer-team-impact-2022/files/9004642/Log.out.with.visual.background.pdf)

##### (User) Account Sect
[USER view of Account HOME.pdf](https://github.com/gmu-cil/summer-team-impact-2022/files/9183486/USER.view.of.Account.HOME.pdf)  |
[USER view of edit Account new.pdf](https://github.com/gmu-cil/summer-team-impact-2022/files/9183490/USER.view.of.edit.Account.new.pdf)  |
[[Final USER] ACCOUNT NEW RIGHTIST CONTRIBUTION.pdf](https://github.com/gmu-cil/summer-team-impact-2022/files/9183491/Final.USER.ACCOUNT.NEW.RIGHTIST.CONTRIBUTION.pdf)  |
[Log out with visual background.pdf](https://github.com/gmu-cil/summer-team-impact-2022/files/9183492/Log.out.with.visual.background.pdf)
ion: 

##### (Admin) Account Section: 

[ADMIN view of Account new – REVISED 1.40 pm – 3.pdf](https://github.com/gmu-cil/summer-team-impact-2022/files/9183430/ADMIN.view.of.Acco
| [ADMIN view of EDIT Account new.pdf](https://github.com/gmu-cil/summer-team-impact-2022/files/9183441/ADMIN.view.of.EDIT.Account.new.pdf)
| [Log out overlay.pdf](https://github.com/gmu-cil/summer-team-impact-2022/files/9183442/Log.out.overlay.pdf)
| [Public Contributions new.pdf](https://github.com/gmu-cil/summer-team-impact-2022/files/9183443/Public.Contributions.new.pdf)
| [[Final ADMIN] ACCOUNT NEW RIGHTIST CONTRIBUTION.pdf](https://github.com/gmu-cil/summer-team-impact-2022/files/9183444/Final.ADMIN.ACCOUNT.NEW.RIGHTIST.CONTRIBUTION.pdf)
| [Account Drop Down ADMIN.pdf](https://github.com/gmu-cil/summer-team-impact-2022/files/9183445/Account.Drop.Down.ADMIN.pdf)
| [ADMIN view of Account gallery upload.pdf](https://github.com/gmu-cil/summer-team-impact-2022/files/9183467/ADMIN.view.of.Account.gallery.upload.pdf)



##### Public Contribution Section: 

[Public Contributions new.pdf](https://github.com/gmu-cil/summer-team-impact-2022/files/9183422/Public.Contributions.new.pdf)   |
[Public Contributions rejected.pdf](https://github.com/gmu-cil/summer-team-impact-2022/files/9183423/Public.Contributions.rejected.pdf)   |
[Public Contributions accepted.pdf](https://github.com/gmu-cil/summer-team-impact-2022/files/9183425/Public.Contributions.accepted.pdf)   |


##### Upload/Request Forms: 

[Modification Request form to Update Victims File Overlay.pdf](https://github.com/gmu-cil/summer-team-impact-2022/files/9183400/Modification.Request.form.to.Update.Victims.File.Overlay.pdf)  |
[[Final ADMIN] ACCOUNT NEW RIGHTIST CONTRIBUTION.pdf](https://github.com/gmu-cil/summer-team-impact-2022/files/9183401/Final.ADMIN.ACCOUNT.NEW.RIGHTIST.CONTRIBUTION.pdf)  |
[[Final USER] ACCOUNT NEW RIGHTIST CONTRIBUTION.pdf](https://github.com/gmu-cil/summer-team-impact-2022/files/9183403/Final.USER.ACCOUNT.NEW.RIGHTIST.CONTRIBUTION.pdf)  |
[ADMIN view of Account gallery upload.pdf](https://github.com/gmu-cil/summer-team-impact-2022/files/9183404/ADMIN.view.of.Account.gallery.upload.pdf)  |
[Gallery upload ADMIN view.pdf](https://github.com/gmu-cil/summer-team-impact-2022/files/9183405/Gallery.upload.ADMIN.view.pdf)

##### Footer Content: 
[About Team.pdf](https://github.com/gmu-cil/summer-team-impact-2022/files/9004618/About.Team.pdf) | [About Team Image Overlay.pdf](https://github.com/gmu-cil/summer-team-impact-2022/files/9004617/About.Team.Image.Overlay.pdf) | [Terms&Conditions_FAQ.pdf](https://github.com/gmu-cil/summer-team-impact-2022/files/9252765/Terms.Conditions_FAQ.pdf)


##### About Team:
[About Team.pdf](https://github.com/gmu-cil/summer-team-impact-2022/files/9144498/About.Team.pdf)
[About Team Image Overlay.pdf](https://github.com/gmu-cil/summer-team-impact-2022/files/9144499/About.Team.Image.Overlay.pdf)

