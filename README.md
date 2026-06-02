[Airtable](https://apify.com/jupri/airtable?fpr=data)

## Welcome To Airtable Dataset Exporter

![dont be sad readme is here](https://images.apifyusercontent.com/dnwgA8DF0Cb90q8FRY3JN3pV9GcfxX5z_IaY8PUb1YI/w:1800/cb:1/aHR0cHM6Ly9yYXcuZ2l0aHVidXNlcmNvbnRlbnQuY29tL0p1cHJpR0gvcmVzb3VyY2VzL21haW4vY2F0cy9jYXRmcmFtZS5wbmc.webp)

### About Airtable.com

![enter image description here](https://images.apifyusercontent.com/bS6SMXEzJuwgHGPwCG45hUhDLKKS4qM_voLFFm-kJIQ/w:1800/cb:1/aHR0cHM6Ly91cGxvYWQud2lraW1lZGlhLm9yZy93aWtpcGVkaWEvY29tbW9ucy90aHVtYi80LzRiL0FpcnRhYmxlX0xvZ28uc3ZnLzMzMHB4LUFpcnRhYmxlX0xvZ28uc3ZnLnBuZw.webp)

**Airtable**  is a  [cloud collaboration](https://en.wikipedia.org/wiki/Cloud_collaboration)  service headquartered in  [San Francisco](https://en.wikipedia.org/wiki/San_Francisco). It was founded in 2012 by Howie Liu, Andrew Ofstad, and Emmett Nicholas.

Airtable is a spreadsheet-database hybrid, with the features of a  [database](https://en.wikipedia.org/wiki/Database)  but applied to a  [spreadsheet](https://en.wikipedia.org/wiki/Spreadsheet). The fields in an Airtable table are similar to cells in a spreadsheet, but have types such as 'checkbox', 'phone number', and 'drop-down list', and can reference file attachments like images.[[1]](https://en.wikipedia.org/wiki/Airtable#cite_note-1)[[2]](https://en.wikipedia.org/wiki/Airtable#cite_note-2)

Users can create a database, set up  [column types](https://en.wikipedia.org/wiki/Data_type), add  [records](https://en.wikipedia.org/wiki/Record_(computer_science)),  [link tables](https://en.wikipedia.org/wiki/Associative_entity)  to one another,  [collaborate](https://en.wikipedia.org/wiki/Collaboration), sort records and publish views to external websites.

### About This Actor

You need to Authorize The Actor to be able to access your Airtable Database. This is only performed once on The first run. The access token will be saved to your `Key-Value` storage named **paws-auth-v1** *(encrypted to add more security)*.

To authorize open the "Live View" tab or visit The URL shown in the console log. You need to grant access to one of your Base.

# STEP 1: INSTALL (required)

- If this is first time using this actor, you required to run the actor through **APIFY** actor `console`, this is performed only once.

```
😼 Authentication needed to complete this operation.
😼 Please visit the following URL or open The "Live View" tab.
🌐 [server] <auth> Server running on https://mq3pf1pe9a2k.runs.apify.net ...
```

- Open `Live View` Tab or visit URL displayed on the Log
- Make sure the popup not blocked by your browser
- Follow the popup Authorization steps.

![](https://images.apifyusercontent.com/7IcqJeMZywlPR06c8EC4eDbGBvVkDScJ3Mxq4241vPI/w:1800/cb:1/aHR0cHM6Ly9yYXcuZ2l0aHVidXNlcmNvbnRlbnQuY29tL0p1cHJpR0gvcmVzb3VyY2VzL2U5MDVkOWU2OTM2YmMyN2ZjN2Y1NTdjOGIzNTMwODFjMjA4N2FkOWQvc2NyZWVuc2hvdHMvYWlydGFibGUtdHV0LTEucG5n.webp)

- Done

# STEP 2: INTEGRATION (optional)

- This actor can run as standalone or used for *integration.*
- On your actor console select **Integration** Tab
- Click **Add Integration**
- On **Generic integrations** section click **Connect Actor or Task**
- *Choose what to connect* search for  **Airtable Exporter** and click **connect**
- Input necessary parameters and click **save**
- Run you actor as usual
- Done

# STEP 3: UNINSTALL

- On your `APIFY Key-Value` storage delete store named **paws-auth-v1**
- On `AIRTABLE` account menu click **Integrations**

![enter image description here](https://images.apifyusercontent.com/lpue0TBuVUOXqytuzOB3xkyMpteVxP7MccI4Deuw2ig/w:1800/cb:1/aHR0cHM6Ly9hcGlmeS11cGxvYWRzLXByb2QuczMuYW1hem9uYXdzLmNvbS9pc3N1ZS81S29TS1ZhcXlmY1E2eU8zaS9xRGhtZ1FlSzVoRk5UeEFOUi1hdC0xMS5wbmc.webp)

- Select **Third-party Integration** and click **Dataset Manager @APIFY**

![enter image description here](https://images.apifyusercontent.com/rYH4638Wbf76A1f-i8-L44UrXmctRAeR8AqEXhyb4-g/w:1800/cb:1/aHR0cHM6Ly9hcGlmeS11cGxvYWRzLXByb2QuczMuYW1hem9uYXdzLmNvbS9pc3N1ZS81S29TS1ZhcXlmY1E2eU8zaS9RSlR3ckxETk5wdFlKczg4RC1hdC0xMi5wbmc.webp)

- Click **Revoke Access**

![enter image description here](https://images.apifyusercontent.com/1ekznaUHfoSCJ-s5Z65j9eWYLe2bQQKz7pfOpzzD2N0/w:1800/cb:1/aHR0cHM6Ly9hcGlmeS11cGxvYWRzLXByb2QuczMuYW1hem9uYXdzLmNvbS9pc3N1ZS81S29TS1ZhcXlmY1E2eU8zaS9wQVNpRDNwaGZqckh1R2Y2Uy1hdC0xMy5wbmc.webp)

## How It's Works

![enter image description here](https://images.apifyusercontent.com/dhQ_SJcuJzb8pelJpsZ1Dx9iTbgiMD6olaQytmkKcho/w:1800/cb:1/aHR0cHM6Ly9pbWFnZXMuYXBpZnl1c2VyY29udGVudC5jb20vdU9XdWQ4aTFoVjcyMGZSOWppQXNZNHp3ZGpoczBGR2JQc0pKZm1YREp6SS9hSFIwY0hNNkx5OWhjR2xtZVMxMWNHeHZZV1J6TFhCeWIyUXVjek11ZFhNdFpXRnpkQzB4TG1GdFlYcHZibUYzY3k1amIyMHZhWE56ZFdVdk5VdHZVMHRXWVhGNVptTlJObmxQTTJrdk0yZHhaM05CZHpWelMzbHRSRGxFU2tzdFlXbHlkR0ZpYkdVdFpteHZkeTV6ZG1jLnN2Zw.webp)