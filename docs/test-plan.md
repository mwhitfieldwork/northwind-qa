# Northwind Test Plan

## 1. Scope (what I will test)
- dashboard
- products
- territories
- contact
- admin

## 2. Out of scope (what I won't test, and why)
- Load and performance testing: not until Lesson 56, and never against the live app
- Google sign-in internals: Google's code, not ours. We only test that the login works.
- Firebase hosting and Railway infrastructure: owned by those providers
- Mobile app: Northwind is web-only

## 3. Top risks
| Risk | Likelihood | Impact | Why it matters |
| --- | --- | --- | --- |
| Order totals calculated wrong | Medium | High | Wrong invoices = lost money and trust |
| Login lets in a bad token | Low | High | Anyone could see or change data |
| Product edit doesn't save to DB | Medium | High | UI shows one thing, DB another |
| Restock agent gives wrong stock numbers | Medium | Medium | Bad reorder decisions |
| Invoice email goes to the wrong person | Low | High | Customer data leak |

## 4. Environments
| Environment | What it is | Allowed tests |
| --- | --- | --- |
| Live | Firebase front end + Railway API + Railway Postgres | Read-only checks only |
| Test | Local API + local Docker Postgres (set up in Lesson 9) | Create, edit, delete, load |

**Browsers:** Chrome (main), Firefox and Safari/WebKit later in Playwright
**Tools:** DBeaver, Jira, Postman, SoapUI, Selenium, Playwright

## 5. Entry and exit criteria
**Entry criteria**
- App is deployed and loads in the browser
- I can log in with a test account
- Database connection works in DBeaver
- Test cases for this area are written

**Exit criteria**
- All planned test cases have been run
- No open High-severity bugs
- Every bug found is logged in Jira
- A short test summary is written in docs/test-runs/