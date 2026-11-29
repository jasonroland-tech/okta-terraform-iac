# Okta Managed as Code with Terraform

> **Loom walkthrough (8 min):** _link coming soon_

**Lab 6 of the Lakeview Health identity series.**

**The problem:** at Lakeview Health, Okta was managed by clicking in the admin console. There was no review before a change, no record of who granted access or why, and nothing caught a quick "temporary" admin grant that never got removed.

**What I built:** the whole Okta org as Terraform code: users, department groups, group rules, an app and its group assignment. Terraform signs in as its own machine identity with a private key, never an admin password. Joiners, movers and leavers are code changes reviewed with `terraform plan`. Manual console changes show up as drift, and a guard blocks accidental user deletion.

**Outcome:** every access change is reviewable before it happens and recorded in Git history. Drift is caught and reverted, a deletion was safely refused, and CI validates every push.

| | |
| --- | --- |
| **Tools** | Terraform, Okta provider, Okta API Services app (private_key_jwt), GitHub Actions, VS Code |
| **Skills** | Identity as code, non human identity, attribute based access, joiner/mover/leaver, drift detection, guardrails, CI |
| **Time** | About 2 hours |

---

## Architecture

```mermaid
flowchart LR
    DEV["Me, in VS Code<br/>terraform plan / apply"]
    KEY["Private key in ~/.okta<br/>(chmod 600, never in Git)"]
    TF["Terraform"]
    subgraph Okta["Okta org"]
        APP["API Services app<br/>scoped grants"]
        U["Users<br/>(from variables.tf)"]
        R["Group rules<br/>by department"]
        G["Dept-* groups"]
        ADM["Role-IAM-Admins<br/>direct, code only"]
        GH["Lakeview GitHub app"]
    end
    GHA["GitHub Actions<br/>fmt + validate"]
    DEV --> TF
    KEY --> TF
    TF -- "signs in as" --> APP
    APP --> U
    U --> R --> G --> GH
    U --> ADM
    DEV -- "git push" --> GHA
```

| Group | How members get in | Grants |
| --- | --- | --- |
| `Dept-Engineering` | Rule: `user.department=="Engineering"` | Lakeview GitHub |
| `Dept-Clinical` | Rule | (none yet) |
| `Dept-Finance` | Rule | (none yet) |
| `Role-IAM-Admins` | Direct membership in code, by pull request only | Admin team |

Admin access is never granted by an attribute, so nobody becomes an admin by changing their own department.

---

## Prerequisites

| Need | Details |
| --- | --- |
| Okta org | A free Okta Integrator Free Plan org, not an employer's |
| API app | An **API Services** app with public key (private key JWT) authentication and the scopes `okta.users.manage`, `okta.groups.manage`, `okta.apps.manage`, `okta.policies.read` |
| Software | Terraform 1.6 or newer, Git, VS Code |
| Private key | Stored outside the repo (`~/.okta`, `chmod 600`) |
| GitHub | A repo for the code; GitHub Actions runs the checks |

## Naming conventions

| Item | Pattern | Example |
| --- | --- | --- |
| Department groups | `Dept-<Department>` | `Dept-Engineering` |
| Group rules | `Rule-Dept-<Department>` | `Rule-Dept-Clinical` |
| Admin roles | `Role-<Team>`, direct membership only | `Role-IAM-Admins` |
| Apps | `<Company> <App>` | `Lakeview GitHub` |
| Terraform files | One file per kind of object | `users.tf`, `groups.tf`, `rules.tf`, `apps.tf` |

---

## How it works

### 1. First apply: the org built from code
One `terraform apply` created 14 resources. Ava and Cara landed in `Dept-Engineering` because of the rule, not because anyone clicked. A second plan shows **no changes**, proving code and Okta match.

Department groups fill themselves from one rule per department ([`rules.tf`](rules.tf)):

```hcl
resource "okta_group_rule" "department" {
  for_each = local.department_groups

  name              = "Rule-Dept-${each.key}"
  status            = "ACTIVE"
  group_assignments = [okta_group.department[each.key].id]
  expression_type   = "urn:okta:expression:1.0"
  expression_value  = "user.department==\"${each.key}\""
}
```

<img src="docs/screenshots/apply-groups-created.png" width="850" alt="Groups created by Terraform">

<img src="docs/screenshots/apply-engineering-by-rule.png" width="850" alt="Dept-Engineering filled by the group rule">

<img src="docs/screenshots/apply-clean-plan.png" width="850" alt="Second plan: no changes">

### 2. Joiner: Erin is hired
Adding Erin to `variables.tf` creates her account. The rule places her in Engineering, and the group gives her the GitHub app.

<img src="docs/screenshots/joiner-apply.png" width="850" alt="Joiner apply creating Erin">

<img src="docs/screenshots/joiner-erin-github.png" width="850" alt="Erin assigned the GitHub app through her group">

### 3. Mover: Ben moves from Clinical to Engineering
Changing Ben's department shows `~` in the plan, an **update in place with the same user ID**, so his MFA and history carry over. He moves groups and gains GitHub.

<img src="docs/screenshots/mover-plan.png" width="850" alt="Mover plan: department updated in place">

<img src="docs/screenshots/mover-ben-github.png" width="850" alt="Ben now has GitHub">

<img src="docs/screenshots/mover-engineering-4-people.png" width="850" alt="Dept-Engineering now has 4 people">

### 4. Leaver: Dan leaves
Dan's status changes to deactivated: **1 change, 0 destroyed**. All access ends, but his account and logs stay for audit.

<img src="docs/screenshots/leaver-plan.png" width="850" alt="Leaver plan: status change only, nothing destroyed">

<img src="docs/screenshots/leaver-dan-deactivated.png" width="850" alt="Dan deactivated in Okta with no apps">

### 5. Drift: a manual change gets caught
I added Ava to `Role-IAM-Admins` by hand in the console. `terraform plan` flagged it, and `apply` removed her, restoring Cara as the only admin.

<img src="docs/screenshots/drift-before-ava-added.png" width="850" alt="Ava added to Role-IAM-Admins by hand">

<img src="docs/screenshots/drift-plan.png" width="850" alt="Plan flags Ava's membership for removal">

<img src="docs/screenshots/drift-after-reverted.png" width="850" alt="Role-IAM-Admins back to Cara only">

### 6. Delete guard: an accidental deletion is refused
With Ava removed from the code, the plan wanted to destroy her, and `prevent_destroy` stopped it: **"Instance cannot be destroyed."** Nothing ran. A real deletion would need the guard removed in its own reviewed change.

```hcl
# users.tf: any plan that would delete a user fails instead of running
lifecycle {
  prevent_destroy = true
}
```

<img src="docs/screenshots/delete-guard-blocked.png" width="850" alt="Plan failing with Instance cannot be destroyed">

### 7. CI checks every push
GitHub Actions runs `terraform fmt -check` and `terraform validate` on every push and pull request.

<img src="docs/screenshots/ci-green.png" width="850" alt="GitHub Actions run passing">

---

## Results

| Test | Expected | Result |
| --- | --- | --- |
| First apply | 4 users, 4 groups, 3 rules, 1 app; second plan clean | ✅ 14 resources |
| Joiner (Erin) | Lands in Dept-Engineering, gets GitHub | ✅ |
| Mover (Ben) | Clinical to Engineering, same user ID, gains GitHub | ✅ |
| Leaver (Dan) | Deactivated, 0 destroyed, account kept | ✅ |
| Drift | Manual admin grant caught and reverted | ✅ |
| Delete guard | Plan that would delete a user fails | ✅ |
| CI | Format and validate pass on push | ✅ |

---

## Verification checklist

- [x] Private key kept outside the repo; no secrets in Git
- [x] First apply created the users, groups, rules and app
- [x] Joiner, mover and leaver each done with a code change and `terraform plan` reviewed first
- [x] Leaver is a status change, not a delete
- [x] Manual change in the console caught as drift by `terraform plan`
- [x] Accidental delete refused by `prevent_destroy`
- [x] GitHub Actions runs `fmt` and `validate` on every push

---

## Troubleshooting and lessons learned

- **`empty access token` / `invalid_client`:** I used the org's display name instead of the org name from the address bar. Turning on debug logging showed the token request going to the wrong place.
- **Read the plan symbols.** `+` create, `~` update in place, `-/+` destroy and recreate. A mover should always be `~`; `-/+` would mean a brand new user.
- **Deactivate, don't delete.** Deleting erases the ID, history and app links that auditors and investigations need.

---

## Cleanup

`prevent_destroy` is doing its job here, so `terraform destroy` will refuse to delete users. To tear the lab down on purpose:

1. Remove the `lifecycle` block from `users.tf` (in a reviewed pull request, in real life).
2. Run `terraform destroy` and read the plan before typing `yes`.
3. In Okta, delete the API Services app's public key, then the app.
4. Delete the private key from `~/.okta`.

## What I'd do in production

- **A custom admin role** for the Terraform app instead of Super Administrator.
- **Remote state with locking** (S3 or HCP Terraform), so state isn't on a laptop and two people can't apply at once. State files are already ignored in Git because they can hold user data.
- **Plan on every pull request** with a required reviewer, and apply only from the pipeline using short lived credentials (OIDC), as in the AWS app platform project.
- **Rotate the API key** on a schedule and alert on its use outside the pipeline.

Rebuild it yourself: [LAB-GUIDE.md](LAB-GUIDE.md).

---

## Lakeview Health identity lab series

| # | Lab | Focus |
| --- | --- | --- |
| 1 | [active-directory-lab](https://github.com/jasonroland-tech/active-directory-lab) | Active Directory domain in Azure |
| 2 | [hybrid-identity-lab](https://github.com/jasonroland-tech/hybrid-identity-lab) | AD to Entra ID with Cloud Sync |
| 3 | [identity-lifecycle-jml-lab](https://github.com/jasonroland-tech/identity-lifecycle-jml-lab) | Joiner, mover, leaver automation |
| 4 | [entra-conditional-access-lab](https://github.com/jasonroland-tech/entra-conditional-access-lab) | Conditional Access and break glass |
| 5 | [entra-saml-sso-lab](https://github.com/jasonroland-tech/entra-saml-sso-lab) | SAML single sign on |
| 6 | **okta-terraform-iac** (this repo) | Okta managed as code with Terraform |
| 7 | [okta-aws-identity-center](https://github.com/jasonroland-tech/okta-aws-identity-center) | Okta SSO and SCIM into AWS |
| 8 | [azure-rbac-policy-lab](https://github.com/jasonroland-tech/azure-rbac-policy-lab) | Azure RBAC, custom roles and Policy |
| 9 | [entra-pim-access-reviews-lab](https://github.com/jasonroland-tech/entra-pim-access-reviews-lab) | Just in time access and access reviews |
| 10 | [okta-identity-audit](https://github.com/jasonroland-tech/okta-identity-audit) | Okta identity audit with Python |
| 11 | [entra-workload-identities-lab](https://github.com/jasonroland-tech/entra-workload-identities-lab) | App registrations, managed identity and consent |
| 12 | [salesforce-access-automation](https://github.com/jasonroland-tech/salesforce-access-automation) | Salesforce provisioning with Okta Workflows (real work) |
| 13 | [okta-wordpress-oidc-migration](https://github.com/jasonroland-tech/okta-wordpress-oidc-migration) | WordPress SSO moved from SAML to OIDC (real work) |
| 14 | [okta-sendgrid-saml-sso](https://github.com/jasonroland-tech/okta-sendgrid-saml-sso) | SendGrid SSO with Okta SAML (real work) |

All names and data are fictional; org details are redacted.
