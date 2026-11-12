## Interview of work for Globy

1. Hi! So, tell me about yourself and your experience as a developer.
R:
    Hello, my name is Pedro. I'm from Peru. I'm a software developer with more than ten years of experience. I started my career with Visual Basic 6. Then I moved to VB.NET, and later to C#. I have always worked with Microsoft technologies. I also have experience with Crystal Reports: versions 8.5, 9, and 13.x. I created and maintained reports in real projects. That's why this role is a good fit for me.

2. Nice. Now, can you tell me more about your hands-on experience with Crystal Reports? What kind of reports did you work on, and what exactly did you do with them?
R:
    Most of my experience is in two areas. First, I created new reports: design, database connections, formulas, grouping, and parameters. I also wrote the SQL queries for the reports. Second, I maintained existing reports, adjusting queries and formatting. For example, I created invoice reports and inventory reports.

3. I see most of your recent work is in C# and Node. This role is a legacy WinForms application in VB.NET. How comfortable are you with VB.NET?
R: 
    Yes, my recent work is mostly in C#. But I worked with VB.NET earlier in my career, several years ago, and I have real experience with it. VB.NET and C# use the same .NET framework and the same libraries, so I can read and debug VB.NET code. The syntax is a small detail for me, and I use AI tools every day. I'm confident I can be productive quickly

4. This role requires writing and optimizing complex T-SQL queries and stored procedures. Can you describe your experience with SQL and database optimization?
R:
    I have strong experience with SQL. I wrote the queries for my Crystal Reports, including joins and grouping. I also know how to optimize queries for better performance, for example, by using indexes or stored procedures.

5. We have over 3,000 Crystal Reports that need to be upgraded to the 13.x runtime. We want to avoid manual inspection. How would you approach automating this validation?
R:
    "To be honest, I haven't executed a full migration of 3,000 reports, but I have a clear plan:
    - I will create a baseline: run the reports with the old runtime and save the output.
    - I will build a small console app using the Crystal Reports SDK to load each report with the new 13.x runtime and the same test data. Then the tool will compare the old output with the new output automatically. Humans only review the differences.
    - For deployment, I will check the 32- versus 64-bit runtime, the binding redirects, and the service pack version."

6. Do you have any questions for us about the role or the team?
R:
    Yes, I have a few questions:
    - What version of Crystal Reports do you use today, and which version are you migrating to?
    - Is the role more about daily maintenance or modernization?
    - What's the timeline for the migration?