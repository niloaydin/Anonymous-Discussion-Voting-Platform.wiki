# Functional Requirements

## 1. Discussion and Voting Creation
- **FR 1.1**: The system shall allow users to create a new discussion with the ability to add a topic.
- **FR 1.2**: The system shall allow the user to generate either a generic participation link or create personalized links for specific emails.
- **FR 1.3**: The system shall allow the user to specify the duration for the discussion and voting periods (e.g., 3 days for discussion, 1 day for voting).
- **FR 1.4**: When the user creates a discussion, they should be prompted to select:
  - Generic link for anyone
  - A list of emails for specific participants, allowing for segmenting participants into predefined groups (e.g., gender, age brackets).
## 2. Link Management
- **FR 2.1**: If the user selects "specific participants via email", the system shall allow the creator to create multiple participant groups from an email list. For example, groups may be defined by gender, age, or other custom criteria.
- **FR 2.2**: The system shall generate unique URLs for each participant in these segmented groups.
- **FR 2.3**: TWhen specific emails are provided, the system shall send an email to each participant with their unique link. Each email shall include the group information if defined.
- **FR 2.4**: If no emails are provided, the system shall generate a single generic link, allowing anyone with the link to participate.

## 3. Pros and Cons Discussion
- **FR 3.1**: The system shall allow participants to add comments under the "Pros" and "Cons" sections.
- **FR 3.2**: The system shall clearly differentiate between "Pros" and "Cons" sections.
- **FR 3.3**: The system shall allow the discussion creator to delete comments posted by others.
- **FR 3.4**: The system shall allow participants to delete their own comments (mechanism for this in a non-authenticated system to be clarified).
- **FR 3.4**: The system may detect and warn users when their comments are similar to existing comments to prevent duplicate content.

## 4. Voting System
- **FR 4.1**: The system shall provide a Yes/No voting mechanism after the discussion period ends.
- **FR 4.2**: The system shall allow participants to cast their votes within the predefined voting period.
- **FR 4.3**: The system shall notify specific participants via email when the voting period starts.
- **FR 4.4**: After voting ends, the system shall display the results (percentage of "Yes" and "No").
- **FR 4.5**: The system shall allow the discussion creator to view poll results by participant group (e.g., gender, age group). Creators can view overall results or filter by specific groups, displaying only the selected group's results if desired.

## 5. Time Management and Countdown
- **FR 5.1**: The system shall display a countdown timer indicating the time remaining for the discussion.
- **FR 5.2**: Once the discussion ends, the system shall automatically enable voting and display a countdown timer for the voting period.
- **FR 5.3**: The system shall automatically close the voting and display the results when the voting period ends.


## 6. Notifications and Email Communication
- **FR 6.1**: The system shall send a notification email to specific participants at the start of the discussion and the voting period.
- **FR 6.2**: The system shall notify the discussion creator when the discussion and voting periods end.

## 7. Discussion Moderation
- **FR 7.1**: The discussion creator shall have the ability to delete or remove comments made by participants.
- **FR 7.2**: The system shall allow participants to delete their own comments.

## 8. Result Display
- **FR 8.1**: The system shall show the voting results once the voting period is complete.
- **FR 8.2**: The system shall allow the discussion creator to select which groups’ results to display, such as all participants, specific groups (e.g., gender, age), or combinations thereof.
