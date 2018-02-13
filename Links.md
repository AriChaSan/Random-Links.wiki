Bored? Read this: (or if it isnt readable just do whatever you can)

add https://
`www.bestjquery.com/2012/12/best-jquery-page-flip-book-effect-with-examples/`
`discordapp.com/oauth2/authorize?&client_id=YOUR_CLIENT_ID_HERE&scope=bot&permissions=0`
`tutorials.botsfloor.com/a-discord-bot-with-asyncio-359a2c99e256`
`campus.datacamp.com/courses/intro-to-python-for-data-science/chapter-3-functions-and-packages?ex=7`
`techarena51.com/blog/buidling-a-database-driven-restful-json-api-in-python-3-with-flask-flask-restful-and-sqlalchemy/.`
`www.nltk.org/book/ch08.html`
`github.com/directcsd/Discord-Bot`
`www.ibm.com/developerworks/community/blogs/jfp/entry/Overfitting_In_Machine_Learning?lang=en`
`github.com/SimonGoring/NeotomaBot`
`machinelearningmastery.com/machine-learning-in-python-step-by-step/`
`github.com/edbullen/NLPBot`
`worldwritable.com/natural-language-processing-for-programmers-c21a4aff3cb9`
`textblob.readthedocs.io/en/dev/`
`github.com/Raid55/slashBot`
`media.readthedocs.org/pdf/discordpy/rewrite/discordpy.pdf`
------------------------------------------------------------`---------------------------------------------------
In Development
----------------------------------------------------------------------------------------------------------------
/*update ticket status to in progress*/
*1. git pull origin development	// get latest code from repository
2. git checkout -b [type]-[ticket number]
(bug = Bug, en = Enhancement, fea = Feature) [-b = branch]
2.A <!--IMPORTANT: DO THE CODE -->
2.B /*check git status*/
3. git add . || full file path	// promote file as commit candidate
4. git commit -m "Bug #{NUMBER} - describe what you did"
*IMPORTANT*
5. git checkout development
6. git pull origin development
*** if development has updates
7. git checkout [type]-[ticket number]
8. git rebase development
[repeat **]
*** else
9. git merge [type]-[ticket number]
10. git push origin development