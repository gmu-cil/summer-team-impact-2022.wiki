## 3/17/23
* If images are uploaded from Profile, they should not be deleted from the Gallery page; if directly uploaded from the Gallery, then it's possible to be deleted. (complete)
* Put some paddings in the row, and make the font size bigger on the Contribution page. (complete) 
* ON the Contribution page, the first column should be the rightist name (instead of Contribution ID). (This would require another server call to get all the details.)
* Look up the design guideline by Bailey and Kristi, and fine-tune the designs (font, size, colors, etc.). (almost complete)


## 1/6/23
### Highest Priority
* Search functionality (Browse page) - 1 month [in progress]
* Deleting image in profile also deletes image in Gallery - 2 days [complete]
* The Approved Contributions page need to be fixed (make it simple) - 1 day [complete]
* Make the research page (graphs) clearer and responsive - 1 day [complete]
* Featured Rightest on the home page is not implemented -- let's just make it static (not slides) by randomly choosing people from profile that has photos. - 2 days [complete]

### Minor tasks as of 1/6/23
* Potentially moving most data from real-time DB to Firebase Storage 
* Account page styling [in progress]
* After browsing a search-based profile, the list needs to be maintained when getting back [in progress]
* Image upload function directly from Gallery (working) but needs some styling
* "Meet the team" page -- maybe muted for now

## Bugs  - (By: Joel) [All bugs are fixed]
- On the Public Contributions page, the "edit" button on the Approved contribution/review is not working. [An; Done; in PR]
- On the Homepage, the button "Learn more about the movement" is not linked. [Joel; Done]
- When try to download the "rightest" profile, all texts are not captured for the download scenario. [Weilon will look into this]
- On the About/Research page, the The "meet the team..." link at the bottom is not linked.
- "Meet the team" page is not done yet and the translation is broken.
- When logged in as admin, then click "log out", the "log out" function is not working.
- On the "rightist" profile page(admin view), the "Modify File" function is not working.
- On the "rightist" profile page(admin view), language switching is not working.
- On the Browse collections page, the description for each "rightist" still contains the initial of their last name. 
- On the "rightist" profile page, inconsistency exists between the birth year under the "Description" and the birth year under the "details". 

## Remaining Tasks (these need to be done THIS WEEK between August 4th and 5th)
0. **[High]** Make sure that the "Rightists" data is correct (e.g., Year of Birth: 1969 is wrong for A Ai feng (1933-)) [Joel, Done]
1. **[High]** Extract Chinese data to match database schemas and put them into json files. [Weilon; will be done today]
2. **[High]** Migrate all the data to the database. (waiting for the Chinese data) [An will do this after the Chinese data is ready]
3. **[High]** On the footer, "FAQ" and "Terms and Contributions" pages are not linked. [Joel; Done]
4. **[High]** On the Public Contributions page, when admin user edit the new contribution, a "save" button should be added to allow admin user to save the work in progress. [An; DONE]
5. **[High]** On the Browse Collections page, enable searching and filtering in Chinese (waiting for the Chinese data).[Yule-Done; Need to wait for the data for testing] 
6. **[High]** On the Public Contribution and Upload pages, change "Occupation" to "Profession" [An; DONE]
7. **[High]** On the Public Contribution and Upload pages, add "Unknown" checkboxes for "Gender" and "Status": Make the fields mandatory [An; DONE]
8. **[High]** On the Public Contributions page, when admin user upload a contribution, the uploaded form should appear in the "New contributions" in Admin account instead of "Approved contribution". [An; DONE]
9. **[High]** On the Home page, About/Other resources needs content/links and some CSS styling. (Bailey and Shanshan will provide links. Joel will implement it.)
10. **[High]** Finally update the database security rules and clean up the components. [Joel; Done]
11. **[High]** Chinese Version of Home page [90% done; Yule; Waiting for English version from the Design Team], Browse page [Done], and profile page [Yule will double check].
12. **[High]** On the Browse Collections page, improve the accuracy of search results by tuning the DB queries. [Yule; Done; in PR]
13. **[High]** On the Public Contribution and Upload pages, there needs to be a "Workplace" field separately, so users can type in Occupation and Workplace separately [Bailey and Kristie will design the form -> let An know, An will implement it, DONE]

## Backlog (to be done after the internship)
- **[High]** On the Admin's Contribution Review Page, the admin user should be able to see both English and Chinese versions of the contribution, so that he/she can manually type in the translated data. [An, DONE]
- **[Medium]** Standardizing the data for Occupation and Workplace (separated in English) using OpenRefine -> save the CSV file. [Yule; not started]
- **[Medium]** In Chinese data currently combined as "Workplace_Combine" [Yule/Weilon separates the field into Occupation and Workplace -> Yule uses OpenRefine to standardize the data -> re-migrate the data to DB]
- **[Medium]** Ideally, On the Public Contributions page, the admin user needs to see two forms. (one with English labels and the other with Chinese labels) (An, DONE)
- **[Medium]** On the home page, all users can view 3 out of 15 featured "rightists" files (the three should be randomly generated from the 15) -- the featured "rightists" can be tagged in the database by including the "featured" field.
- **[Medium]** Carousel for select "rightists" on the homepage for random images among the 15 image pool. The profile image should be clickable so it directs to the Profile page [Design is ready] 




