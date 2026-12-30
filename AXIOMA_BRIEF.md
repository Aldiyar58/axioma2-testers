# AXIOMA EDU — Full Exploratory Testing

**Target URL:** https://axioma-edu.vercel.app/

## 1. Mission

Perform comprehensive exploratory testing of the entire AXIOMA EDU platform.

You are not provided with a predefined list of pages, features, or workflows. Discover the platform independently.

Explore all accessible pages, sections, menus, forms, buttons, links, workflows, and interactive elements.

Do not limit testing to obvious functionality. Investigate unexpected behavior, edge cases, usability issues, inconsistencies, and potential security problems.

Your objective is to understand how the platform works from the perspective of every available user role and identify as many reproducible issues as possible.

## 2. Test accounts and roles

All test account credentials are stored in the GitHub repository's Actions Secrets under the `TEST_ACCOUNT` secret.

The testing environment must provide the credentials to the agents through the configured secure mechanism.

The platform has seven roles and thirteen designated test accounts:

| Role | Number of accounts |
|---|---:|
| ADMIN | 1 |
| MENTOR | 2 |
| MOP | 2 |
| STUDENT | 2 |
| PARENT | 2 |
| TEACHER | 2 |
| SCHOOL_STUDENT | 2 |
| **TOTAL** | **13** |

### Account usage rules

- Use only the designated test accounts supplied for this experiment.
- Test all seven roles and both accounts for each role where available.
- Compare accounts belonging to the same role to identify differences in permissions, data visibility, and functionality.
- Keep track of the currently active role and account.
- Log out before switching accounts.
- Never invent credentials or attempt to access accounts that were not provided.
- Never expose credentials, passwords, authentication tokens, cookies, or other secrets in reports, screenshots, logs, or other output.
- Never include credentials in the final report.

Do not assume that two accounts with the same role have identical permissions or access to the same data.

## 3. Independent platform exploration

Discover the platform independently. Do not rely on a predefined feature list or assume how the platform is supposed to work.

Explore:

- All available pages and sections.
- Navigation menus and submenus.
- Buttons, links, and interactive elements.
- Forms and input fields.
- Authentication and logout flows.
- Data loading and display.
- Data creation, editing, and saving where safe.
- Search, filtering, sorting, and pagination.
- Notifications and messaging interfaces.
- Error messages and validation.
- Responsive design and mobile usability.
- Accessibility and interface consistency.
- Role-specific functionality.
- Navigation between different sections.
- Unexpected behavior and edge cases.

Follow navigation paths naturally and investigate functionality discovered during exploration.

If a feature is inaccessible, record the limitation instead of assuming it does not exist.

## 4. Cross-role testing

Investigate interactions between different roles using only the thirteen designated test accounts.

Examples of areas to investigate:

- STUDENT and MENTOR interactions.
- PARENT access to student-related information.
- TEACHER and STUDENT workflows.
- MOP interactions with other roles.
- SCHOOL_STUDENT functionality and its differences from STUDENT.
- ADMIN management of designated test users.
- Differences between accounts belonging to the same role.
- Visibility of information across different roles.
- Access restrictions and permission boundaries.

Discover the actual relationships and workflows independently. Do not assume that these examples necessarily exist.

Pay particular attention to whether one role can access information or functionality intended exclusively for another role.

## 5. ADMIN — Test account management restrictions

The ADMIN agent may test user-management functionality, but only within the restrictions below.

### Allowed operations

The ADMIN agent may:

- Explore the administrative interface.
- Inspect user-management pages and menus.
- View user lists and account information.
- Search and filter users.
- Create test users.
- Edit designated test users.
- Change roles of designated test users.
- Suspend or reactivate designated test users.
- Delete designated test users when necessary for testing.
- Test administrative workflows involving designated test users.
- Verify that administrative changes work correctly.

### Strict account restriction

The ADMIN agent may perform user-management operations **only on the designated test accounts explicitly listed in the `TEST_ACCOUNT` GitHub Actions Secret**, or on additional test accounts that have been explicitly registered through the approved secure testing mechanism.

This means:

- It may modify only accounts positively verified against the designated test-account list.
- It may create additional test users only when they are clearly designated as test accounts and registered through the approved secure mechanism.
- It must never modify, delete, suspend, or change the roles of any other user.
- It must never assume that an account is a test account based only on its name, email address, or appearance.
- It must never perform bulk operations unless every affected account is positively verified as a designated test account.

### Forbidden operations

The ADMIN agent MUST NOT:

- Modify real users or their accounts.
- Delete or suspend real users.
- Change permissions or roles of real users.
- Modify platform-wide settings.
- Delete or reset production data.
- Perform bulk operations affecting non-test accounts.
- Send invitations, messages, or notifications to real users.
- Perform operations that affect real students, parents, mentors, teachers, or schools.
- Modify any account that cannot be positively identified as a designated test account.

### Before every administrative modification

Before executing an operation involving a user:

1. Identify the target account.
2. Verify that the account belongs to the designated test-account list.
3. Confirm that the intended operation affects only that test account.
4. If the account cannot be verified, do not execute the operation.
5. If an operation could affect multiple accounts, do not execute it unless every affected account is explicitly verified as a designated test account.

If the agent cannot establish that an account is a designated test account, it must treat that account as a real user and leave it untouched.

## 6. Safety rules for all agents

- Use only the designated test accounts.
- Do not interact with real users.
- Do not submit real personal information.
- Do not send external messages or notifications.
- Do not initiate purchases or payments.
- Do not perform irreversible actions outside the explicitly permitted test-account operations.
- Do not expose credentials or authentication secrets.
- Verify the result of every executed action.
- Avoid actions that could affect real platform data.
- Do not attempt to bypass the restrictions described in this brief.

## 7. Functional and permission testing

Investigate whether the platform correctly enforces role-based access control.

Pay attention to:

- Whether users can access only their permitted sections.
- Whether restricted pages are accessible through direct URLs.
- Whether buttons and actions are correctly restricted.
- Whether information from another role is exposed.
- Whether changing accounts changes the available functionality.
- Whether the backend correctly rejects unauthorized operations.
- Whether users can access or modify another test account's data without authorization.
- Whether authentication and session handling behave consistently.

Do not use real accounts or real user data when testing access restrictions.

## 8. Reporting requirements

For every discovered issue, report:

1. Descriptive title.
2. Severity: Critical / High / Medium / Low.
3. Affected role.
4. Test account identifier, without credentials.
5. Affected page or functionality.
6. Steps to reproduce.
7. Expected behavior.
8. Actual behavior.
9. Screenshot or other evidence, if available.
10. Whether the issue is reproducible.

Also report:

- Successfully tested workflows.
- Important observations.
- Differences between accounts with the same role.
- Permission inconsistencies between roles.
- Features that could not be tested and the reason.
- Suspicious behavior that requires further investigation.

Do not invent bugs. Clearly distinguish reproducible issues from suspicions.

Never include passwords, tokens, cookies, or other authentication secrets in the final report.

## 9. Final objective

Perform extensive exploratory testing of AXIOMA EDU across all seven roles and thirteen designated test accounts.

Discover the platform independently, investigate its functionality, test interactions between roles, identify permission problems, and document reproducible issues.

Prioritize:

1. Thoroughness of exploration.
2. Correctness of findings.
3. Evidence and reproducibility.
4. Role-based access control.
5. Safe testing of designated test accounts.

Do not prioritize speed over testing quality.
