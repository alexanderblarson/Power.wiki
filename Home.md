Welcome to the Power wiki!

## Incorrect:
First line of text.
Second line of text.

    ## This will result in the following:
    First line of text. Second line of text.

## Correct:
First line of text.

Second line of text.

    ## This will result in the following:
    First line of text. 

















Using Templates
The  Wiki has a number of templates set up to save you some typing and keep things looking uniform. Templates are used by inserting double curly brackets:

{{ templatename | param1=value | param2=value }}
We have the following templates set up:

-- Header:
{{ header 
| description=xxx 
| breadcrumbs=xxx 
| thumb=xxx        -- "thumb" is optional
| categorylist=xxx 
}}

-- Users:
{{ users
| name1=xxx 
| connection1=xxx 
}}

-- Stakeholders:
{{ stakeholders 
| name1=xxx 
| connection1=xxx 
}}

-- Executive Sponsors:
{{ executivesponsors 
| name1=xxx 
| connection1=xxx 
}}

--What Why How blocks:
{{ whatwhyhow
| what=xxxx
| why=xxxx
| how=
* xxxx
* xxxx
}}

--Naming convention:
{{namingconvention | <part1>_<part2>__.<part3>}}   -- See below for more info

--Hidden section (collapsible section):
{{hiddensection 
| level=xx 
| title=xxxx 
| description=xxxx 
| content=              -- description is optional
content to be hidden.
}}

-- SQL Server Comment:
{{SQLServerComment | server.database.dbo.object}}

-- Escaping Exclamation Marks and Equal Signs within other templates
{{!}}
{{=}}