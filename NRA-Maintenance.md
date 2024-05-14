This document covers updating and maintenance procedures of the National Access Point Reference Architecture (NRA). We recognise several types of feedback.

# Types of feedback

We recognize three types of feedback:

-   **Review Feedback**: Based on the review of the documents/outputs
    produced by the NRA team.

-   **Affirmation Feedback**: Based on an issue/topic identified by the
    NRA team and resolved with the identified interested party.

-   **Specific Feedback**: Based on expected input from NAPCORE
    demonstrators.

## Identification of Actors

-   **NRA Maintainers**: BW, PB (HD)

-   **NRA Team**: A larger group composed of WG2.3 participants.

# Review Feedback 

This is regular feedback to comment on NRA products, documents, and
architecture views. It could take the form of an issue in issue tracking
software such as GitHub (to be set up) or an MS Word template.

Both review feedback forms are meant for documenting a proposed change
by an outside party, so the resolution of the feedback must be done by
the NRA team and must be recorded.

## Feedback Input 

### MS Word Template 

Based on the feedback request or from its initiative, a reviewing
party sends out a filled-in MS Word document to the NRA team (address to
be set up).

The template is based on the ISO IEC template and consists of a table
with the following columns:

-   **MB/ID**: Member body or organization or individual that created
    the comment.

NRA specific:

-   **View / Type / Object Name**: Three columns specifying what is
    being commented upon. Comments for the whole view have the type and
    object name undefined.

    -   **View**: Motivational layer, user needs, functional physical,
        organizational, communication, and security view.

    -   **Type**: Object type as it is specified in EA: data flow,
        function, application, etc.

    -   **Object Name**: Name of the object as it appears in EA.

NLKF specific:

-   **View: NLKF / Type = Category / Object Name = KPI number**: Three
    columns specifying what is being commented upon. Comments for the
    whole view have type and object name undefined.

    -   **View**: set to NLKF for all or general.

    -   **Type/category**: Category of a KPI as defined in the framework
        (e.g. accessibility).

    -   **Object Name/KPI number**: the number of KPI.

General

-   **Type of Comment**: General, editorial, technical.

-   **Comments**: The comment with justification is placed here.

-   **Proposed Change**: How the comment should be resolved. / Including
    a picture or a link to online document

-   **Observation**: How the comment was resolved by the NRA team.

### GitHub Issue 

Based on the feedback request or from its initiative, a reviewing
party files an issue on GitHub with the same content as in the MS Word
template. The issue is then processed by the NRA team.

## Feedback Processing

1.  NRA maintainers receive the feedback input

    a.  classify the issue (by tags) and schedule it for a resolution
        proposal.

    b.  Propose a resolution of the feedback (comment).

2.  **Optional**: discuss cross-related issues with the NLKF maintainers
    team / based on the issue

3.  During the NRA comments resolution meeting (NRA team + commenting
    party), the decision is made on how to address the issue.

4.  It is either directly resolved at the comment resolution meeting or
    processed later based on the taken decision.

TODO: align it with the maintenance proposed of the WG4.4.

# Affirmation Feedback 

A specific issue is identified within the NRA that needs affirmation by
another working group (the ownership by the other group is clear). For
example, a decision on the standards to be applied for interfaces or
processes to be realized by NAP, etc.

The procedure is as follows:

-   The NRA team, while working on the NRA, identifies an issue where
    affirmation is needed.

-   NRA maintainers propose a resolution of the identified problem AND
    responsible WG.

-   The NRA team sets up a meeting with the responsible WG, where the
    issue is presented and decided/affirmed/rejected by the responsible
    WG.

-   Based on the decision of the responsible WG, the NRA maintainers
    process the change to the NRA.

The affirmation serves to involve responsible WGs in the important NRA
aspects. The affirmation actions are needed, for example, for:

-   **\[WG4.4\] Metadata Standards**: Resolving what parts and how it
    shall be referenced within NRA.

-   **\[WG2.2\] Data Sets / Service Profiles**: Resolving which profiles
    are recommended for delegated acts.

-   And others, not yet identified.

# Specific Feedback 

This type of feedback is reserved for demonstrators to bring **back any
good practice/information** about what platform has been used, what
approach has been taken, how it was organized, etc.

The feedback is organized into sections with specific information:

-   **Licenses**: What license (for data/service usage and NAP usage
    (metadata)) types have been necessary to use in the demonstrator and
    if there is a lesson learned (e.g., what type is most useful or what
    licenses are needed for what part of the practice and how they were
    collected, etc.).

-   **Interfaces**: What interfaces have been used with what software
    solution and what transport protocol, and if there is a lesson
    learned (e.g., what was found to be useful, most accepted, what
    software solutions are preferred, what security was deemed
    sufficient, what procedures, etc.).

-   **Specification**: What data/service/metadata specification
    (standard or protocol specification, profile) has been used and with
    what outcome, and if there is a lesson learned (e.g., what
    specification for what data type, how was the implementation
    realized, shared code, tags used).

-   **Functionality**: What functionality is needed at NAP to make the
    demonstrator work and what functionality of the demonstrator is seen
    as beneficial to be adopted by NAPs.

-   **Processes**: What processes realized by the demonstrator are
    relevant for NAP and could be adopted in full or partially by NAP.
    For example, registration of users, and how specifically (compare
    with current NRA)

-   **Quality Parameters/Requirements**: Did the demonstrator yield any
    specific information about quality parameters of the NAP, or if
    there are any recommendations on the quality of the NRA service.

-   **Additional Info**: Any other good practice that did not fit into
    previous categories but is beneficial for NAP.

The intention is to identify good practices, resolutions, software code
that could be reused by other NAPs.
