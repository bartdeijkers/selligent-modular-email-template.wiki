Steps to configure the template v2.7.8.3 :
1. Git Clone the selligent-modular-email-template repository to a local path
2. Create the article table described in the \V2\readme.md file
3. Create an empty template in Selligent
4. Configure the default DOMAIN,FROM,TO, REPLY, AUDIENCE and STORAGE settings
5. Go to the Components tab and add a new article container named 'ARTICLES'
6. Add article container filter 'main' to the newly created 'ARTICLES'. 
   IMPORTANT: Custom filter in last tab 'filters' should have 
   value '1=1' (without quotes) to avoid conditional constraint problems
7. define the article container field types and options using the readme.md
8. Add the dynamic text fields also described in the readme.md
9. Copy the content of \v2\structure\sections\_styles.html to the dynamic text 
   field 'STYLES'
10. Copy the content of \v2\structure\01_doctype.html in the Properties tab
    under section HTML>DocType in the SIM editor
11. Copy the content of \v2\structure\02_head.html in the Properties tab
    under section HTML>HTML header in the SIM editor
12. Copy the content of \v2\structure\03_body.html in the Properties tab
    under section HTML>Body attributes in the SIM editor
13. Go to the Source tab and add the following sections
   - 01-articles-admin
   - 02-webversion
   - 03-content
   - 04-user-custom
14. Copy the content of \v2\structure\sections\01-articles_admin.html to 
    section 01-articles-admin
15. Copy the content of \v2\structure\sections\02-webversion.html to 
    section 02-webversion
16. Copy the content of \v2\structure\sections\03-content.html to 
    section 03-content
17. Copy the content of \v2\structure\sections\04-user-custom.html to 
    section 04-user-custom
18. Copy the content of \v2\structure\sections\_textversion.html to the 
    text version tab in the sim source editor
19. upload the contents of \v1\images\templates\fa to an image 
    folder. and define the urls in the BUTTON_ICON parameter optionlist in the 
    ARTICLES articles container.
20. configure the default hyperlinks in the Links tab
21. configure the dynamic text parameters

