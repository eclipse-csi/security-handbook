# Vulnerability Handling for Reporters and Researchers

This page explains how to report a security vulnerability to an Eclipse Foundation project and what happens after the report is filed. It is the reporter's counterpart to [Vulnerability Handling for Eclipse Committers and Project Leads](handling.md), which describes the same process from the project's side.

The governing document is the [Eclipse Foundation Security Policy](https://www.eclipse.org/security/policy/); the [Eclipse Foundation Baseline Security Policy](https://www.eclipse.org/security/baseline/) is its operational companion. Where this page and those documents differ, they govern.

The EF Security Team is available to help at any point: <security@eclipse-foundation.org>.

## Background

Eclipse Foundation projects practise coordinated disclosure. A report is handled confidentially by the project's security team and the Eclipse Foundation (EF) Security Team until a fix is released and a CVE record is published, or until the report is closed as a regular bug or not considered as a vulnerability. Under the Security Policy, projects are expected to resolve a vulnerability within three months of the report. That period can be extended by agreement with the EF Security Team; what happens at the deadline is decided case by case by the EF Security Team and the project security team, in line with the Security Policy.

The Eclipse Foundation is the CVE Numbering Authority (CNA) for all its projects. CVE IDs for Eclipse Foundation projects are assigned by the EF Security Team and requested by the project, not by the reporter.

## Who's involved

**Reporter:** whoever reported the issue, whether an independent researcher, a downstream user, or someone from another project.

**Project Security Team:** the project's own committers who handle vulnerability reports for that project, as defined in the [Project Handbook](https://www.eclipse.org/projects/handbook/#projects-security-team). They assess the report, develop the fix and request the CVE.

**EF Security Team:** the Eclipse Foundation's security staff ([team page](https://www.eclipse.org/security/team/)). They confirm receipt, route the report to the project, operate the Foundation's CNA, publish CVE records, and mediate when the reporter and the project disagree.

## TL;DR

1. **Find the project's channel** in its SECURITY.md: a confidential issue in the Eclipse Foundation vulnerability reports tracker on GitLab, or a private report through GitHub Security Advisories. When in doubt, use the GitLab tracker.
2. **Report confidentially**, using the template, one vulnerability per report. Never through a public issue, pull request, mailing list or chat.
3. **Wait for the acknowledgement:** the EF Security Team confirms receipt within one working day; the project security team responds within about two working days.
4. **Keep the report confidential** until the fix is released and the CVE record is published, or the report is closed.
5. **Do not request a CVE** from the Foundation, from GitHub, or from any other CNA. The project requests it, and a confirmed vulnerability gets one by default.
6. **Credit is given by default**, under the name the report was filed with.

## Where to report

Check the project's SECURITY.md file in its repository first. It names the channel the project uses, and may say which versions are supported. Where the project publishes a threat model, read it before reporting: it states what the project treats as trusted and what it disclaims, and a finding that falls inside the project's trust boundary will be triaged as not a vulnerability.

Eclipse Foundation projects use one of two channels:

- **GitLab:** a confidential issue in the [Eclipse Foundation vulnerability reports tracker](https://gitlab.eclipse.org/security/vulnerability-reports/). Use the [New Vulnerability template](https://gitlab.eclipse.org/security/vulnerability-reports/-/work_items/new?issue%5Bconfidential%5D=true). An Eclipse Foundation account is needed; creating one is free.
- **GitHub:** a private report through [GitHub Security Advisories](https://docs.github.com/en/code-security/how-tos/report-and-fix-vulnerabilities/report-privately) on the project's repository, where the project has enabled private vulnerability reporting.

If the project has no SECURITY.md, if its GitHub repository does not offer "Report a vulnerability", or if it is unclear which project is affected, use the GitLab tracker: the EF Security Team routes the report to the right project.

**Email reporting has been deprecated.** A report sent by email is answered with a request to file it in one of the two channels above. The address is for contact and escalation only, not for filing reports.

**These are the only channels.** Third-party bug bounty or vulnerability marketplace sites that list Eclipse Foundation projects have no relationship with the Foundation and do not pass submissions on to the projects; a finding submitted there is handled under that site's terms, not the Foundation's, and may become public or be sold before the project hears of it. See [Report vulnerabilities to Eclipse Foundation projects, not sorona.xyz](https://blogs.eclipse.org/post/mika%C3%ABl-barbero/report-vulnerabilities-eclipse-foundation-projects-not-soronaxyz). A reporter who has already submitted a finding to such a site should also report it through one of the channels above and say so, so that the fix and the disclosure can be planned with that in mind.

## Writing the report

**Make it confidential.** On GitLab, the template marks the report confidential through the `/confidential` line in its description: leave that line in place. If it is removed, the issue will be created public, which is a disclosure and cannot be undone. The confidential checkbox on the form should also be ticked; confirm both before submitting. On GitHub, private vulnerability reports are confidential by design.

**Use the template.** The GitLab template and the GitHub form ask for the same things: the affected project and component, the affected versions, a description of the weakness and its impact, steps to reproduce, and any suggested mitigation. A report that answers all of them is triaged in days; one that does not is sent back with questions. Keep the template's headings and write the content as plain Markdown; a report that is one block of text, or that replaces the template with a scanner's raw output, is sent back.

**Verify before reporting, and say if AI was used.** A tool's output is a lead, not a finding. Before filing, confirm that the code path is reachable by an attacker, that the impact is real, and that the issue reproduces against a current version; include the working reproduction. State in the report whether AI tooling was used to find or write it up. Unverified reports take longer to triage, and a reporter whose reports repeatedly do not reproduce will find later ones triaged last.

**Keep everything in the report.** Put the description, reproduction steps and short proof-of-concept code inline, in readable Markdown. Do not link to resources outside the report since a public proof of concept is a disclosure. Attachments such as screenshots or logs are accepted; attach them to the report itself rather than hosting them elsewhere.

**One vulnerability per report.** Distinct issues get distinct reports, even in the same project; each may get its own CVE. If several issues share one root cause and cannot be fixed independently, they belong in one report.

**Say so if it is urgent.** If the vulnerability is being actively exploited, if credentials or signing keys are exposed, or if other projects are affected, state that in the first line of the report and also email <security@eclipse-foundation.org>. These cases skip the normal cadence.

## What happens next

| Time since report | What happens |
|---|---|
| Within 1 working day | The EF Security Team confirms receipt and assigns the report to the project security team. That confirmation only says the report arrived; it is not an assessment. |
| Within 3 working days | The project security team's first response is due. A first response may be no more than an acknowledgement that someone is looking at it. |
| Triage | The project security team classifies the report as a confirmed vulnerability, a regular bug, or not a vulnerability, and says why in the report. |
| 30 days without activity | Automated reminder in the report, visible to the reporter and the project. |
| 2 weeks before the deadline | Reminder that the disclosure deadline is approaching. |
| 3 months | Eclipse Foundation policy expects the vulnerability to be resolved. Extensions may be granted by the EF Security Team. |
| After the deadline | Reminder that the deadline has passed; overdue reports are reviewed weekly by the EF Security Team and escalated through the project's leadership chain. |
| At release | The fix is released, the CVE record is published, and confidentiality is lifted from the report, which becomes public. |

**Confirmed vulnerability.** The project security team tells the reporter that a fix is being worked on and, where possible, when. The project reserves a CVE ID with the EF Security Team. The fix is developed, in private where possible, and released; the CVE record is published alongside the release, so that adopters have a version to upgrade to. The project may share the fix and a draft advisory with the reporter beforehand; the reporter's review is welcome but the release does not wait for it.

**Regular bug or not a vulnerability.** The project explains the reasoning in the report. The report is then made public and closed, since there is nothing to embargo. Anything in the report will therefore be visible; a reporter who included details that should stay private even if the issue is not a vulnerability should say so before the report is closed.

**Duplicate.** If the issue has already been reported, the report is marked as a duplicate and the reporter is told that it is already being handled. A duplicate stays confidential until the original is disclosed, because publishing it early would disclose the original. The credit goes to the first reporter.

**Archived or terminated project.** An archived or terminated project has no project security team, so the report is not assessed and no CVE is assigned. The EF Security Team checks the report, tells the reporter, and makes the report public and closes it. There is nobody to fix the issue and no release for adopters to upgrade to; the public report is the record. A project's state is shown on its page at [projects.eclipse.org](https://projects.eclipse.org/).

**Mature project with low activity.** A project in maintenance mode is still an active project, and the report is handled the same way as any other; the response may take longer. If the project concludes that it cannot fix the issue, it resolves the report with a risk analysis, and a CVE is still assigned, with a note in the record that no fix is available, so that adopters learn there is none. The report is made public at disclosure as usual.

**Disagreement.** The project security team decides whether a report describes a vulnerability. If the reporter disagrees with that assessment, say so in the report with the reasoning; most disagreements come down to what the project treats as trusted.

## Confidentiality

Everything in the report is under embargo until the fix is released and the CVE record is published, or until the report is closed as a regular bug or not a vulnerability. During the embargo:

- Do not publish, present, or discuss the vulnerability anywhere public, and do not share it privately with third parties without agreeing it in the report first.
- Do not use a reserved CVE ID anywhere public before the record is published.
- Do not test against systems that are not under the reporter's control. Reading and running the project's code is research; probing a deployment belonging to someone else is not.

**A write-up or blog post is welcome after disclosure.** Agree the date in the report; the usual practice is to publish on or after the day the fix and the CVE are released.

**The disclosure deadline cuts both ways.** A project that cannot fix the issue within three months is expected to ask for an extension in the report, with reasons; a reporter who is asked to hold back beyond the deadline can expect those reasons. If the deadline passes without a resolution and without an agreed extension, the EF Security Team decides on disclosure in line with the Security Policy; the reporter should raise the question in the report rather than publish unilaterally.

If a report receives no response at all, write to <security@eclipse-foundation.org> rather than escalating in public.

## CVEs and credit

**Reporters do not request CVEs.** The Eclipse Foundation assigns CVE IDs for its projects as a CNA, on request of the project security team. A reporter must not request a CVE for Eclipse Foundation software from another CNA or from MITRE and should not ask an employer's CNA to do so: a record assigned elsewhere has to be transferred back to the Foundation before it can be corrected, which delays publication. The default for a confirmed vulnerability is that a CVE is assigned.

**Credit is given by default.** The reporter is credited in the CVE record under the name the report was filed with. To be credited differently, or not at all, say so in the report. Credit never appears in the CVE description, as a CVE program rule; projects may additionally credit the reporter in their own advisory. Rediscovery is not credited: where an issue was already reported, credit goes to the first reporter.

**Published records.** Once published, the CVE record is listed on the [Eclipse Known Vulnerabilities](https://www.eclipse.org/security/known/) page and the report becomes public. If the published record is wrong, contact the EF Security Team; the Foundation owns the record and can correct it.

## Reporting through GitHub Security Advisories

Some things to know when the project's channel is GitHub:

- **Private vulnerability reporting must be enabled on the repository.** If the "Report a vulnerability" button is missing under the repository's Security tab, the project has not enabled it; use the GitLab tracker instead rather than opening an issue.
- **The reporter is added as a collaborator and credited automatically** when the report is submitted. Collaborators see the advisory and its regular comments, and can take part in the discussion. The project's internal comments are not visible to the reporter.
- **Only the project can act on the advisory.** The reporter files the report. Accepting the report as a draft, creating the temporary private fork for the fix, adding the CVE ID and publishing the advisory are done by the project and the EF Security Team.
- **The CVE ID is still assigned by the Eclipse Foundation.** The project enters the ID reserved by the EF Security Team into the advisory; GitHub's own "Request CVE" option is not used for Eclipse Foundation projects.
- **GitHub rate-limits private reports.** A reporter can file at most 5 reports to one repository and 25 across all repositories per 24 hours, and a repository accepts at most 10 reports per 24 hours from all reporters combined unless the project changes that number. Reports to a repository where the reporter has been marked as a trusted reporter are exempt and do not count toward the global limit. The per-repository limit is the one researchers filing several findings against one project run into; spreading the reports over several days avoids it.
- **Only the advisory body is published, not the comment thread.** Anything the reporter wants to appear in the published advisory should go into the description, or be agreed with the project before publication.

## Reporting through the GitLab tracker

- **An Eclipse Foundation account is needed to create an issue.** Log in to gitlab.eclipse.org once with the account before following any link to a confidential issue; otherwise GitLab shows a "404" page instead of the report.
- **Reports are confidential issues;** only the reporter, the project security team and the EF Security Team can see them. Other people are added only by the EF Security Team, and only after it has been agreed in the report.
- **The report becomes public when confidentiality is lifted at disclosure, including its comments.** Write with that in mind.

## Getting help

- EF Security Team: <security@eclipse-foundation.org>
- Report a vulnerability: [New Vulnerability template](https://gitlab.eclipse.org/security/vulnerability-reports/-/work_items/new?issue%5Bconfidential%5D=true)
- [Security at the Eclipse Foundation](https://www.eclipse.org/security/)
- [Eclipse Foundation Security Policy](https://www.eclipse.org/security/policy/)
- [Eclipse Foundation Baseline Security Policy](https://www.eclipse.org/security/baseline/)
- [Eclipse Known Vulnerabilities](https://www.eclipse.org/security/known/)
- [Vulnerability Handling for Eclipse Committers and Project Leads](handling.md)
- GitHub: [Privately reporting a security vulnerability](https://docs.github.com/en/code-security/how-tos/report-and-fix-vulnerabilities/report-privately)
