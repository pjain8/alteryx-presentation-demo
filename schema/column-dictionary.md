# Column dictionary

_Agreed Dec 6, 2026._

The client is a fictional **regional health plan**. Its claims file arrives with short, cryptic column names (the **raw name**). Part of Problem 1 is renaming them to spelled-out names our claim-checking system expects (the **clean name**).

The file has one row per **claim line**. A claim is one bill from a provider, and each line on it is one service.

**50 columns**: 47 from the client's file, plus 3 we create (marked _new_). **Problem**: P1 = make the data usable, P2 = show savings, Both = both.

## Claim (6)

| Raw name | Clean name | What it means | Problem |
|---|---|---|---|
| clm_id | Claim_Number | ID of the claim. The last 2 digits are the version: `00` is the original, `01`, `02`… are corrections. | Both |
| clm_line_nbr | Line_Number | Position of the line within the claim. | Both |
| clm_freq_cd | Claim_Frequency_Code | New claim, replacement or cancellation. | P1 |
| clm_form_cd | Claim_Form_Code | `PROF` (doctor's bill) or `FCLTY` (hospital's bill). | P1 |
| _new_ | Claim_Type | professional, inpatient (hospital stay) or outpatient. | Both |
| clm_rcv_dt | Claim_Received_Date | Date the plan received the claim. Splits the data into monthly batches. | Both |

## Patient (7)

| Raw name | Clean name | What it means | Problem |
|---|---|---|---|
| mbr_id | Patient_Member_ID | The patient's insurance ID. | P1 |
| first_name | Patient_First_Name | Fake in the demo. | P1 |
| last_name | Patient_Last_Name | Fake in the demo. A hidden line break here broke some rows in two. | P1 |
| birth_dt | Patient_Date_of_Birth | Used by age-based rules. | Both |
| gender | Patient_Gender | M, F or U (unknown). | Both |
| sub_relationship | Relation_of_Patient_to_Subscriber | Whether the patient is the policyholder or a dependent. | P1 |
| lob_cd | Line_of_Business | Type of coverage, e.g. Commercial, Medicare, Medicaid. | Both |

## Provider (7)

| Raw name | Clean name | What it means | Problem |
|---|---|---|---|
| rend_npi | Rendering_Provider_NPI | National Provider ID of the doctor who did the service. Sometimes blank. | Both |
| _new_ | Rendering_Provider_Taxonomy | The doctor's specialty, looked up from the public national provider registry (NPPES). | Both |
| bill_npi | Billing_Provider_NPI | National Provider ID of whoever sent the bill. | Both |
| refer_npi | Referring_Provider_NPI | The doctor who sent the patient. | P1 |
| tin_nbr | Billing_Provider_Tax_ID | The billing provider's tax ID. | P2 |
| prov_nm | Billing_Provider_Name | Name of the billing practice or organization. | P2 |
| in_network | In_Network_Indicator | Whether the provider has a contract with the plan. | P2 |

## Service (17)

| Raw name | Clean name | What it means | Problem |
|---|---|---|---|
| srvc_from_dt | Service_Date_Start | First day of the service. | Both |
| srvc_thru_dt | Service_Date_End | Last day of the service. | Both |
| pos_cd | Place_of_Service_Code | Where it happened: `11` office, `21` inpatient hospital, `22` outpatient hospital. | Both |
| srvc_cd | Procedure_Code | What was done (CPT/HCPCS code). Sometimes blank. | Both |
| srvc_revn_id | Revenue_Code | Hospital department or cost category. | Both |
| mod_cd_1 … mod_cd_4 | Procedure_Modifier_1 … 4 | Extra detail, e.g. left side, repeat service. (4 columns) | Both |
| allw_unit_cnt | Service_Unit_Count | Units billed. | Both |
| diag_cd_1 … diag_cd_4 | Diagnosis_Code_1 … 4 | Why it was done (ICD-10 codes). (4 columns) | Both |
| icd_vers_nbr | ICD_Version | Which edition of the diagnosis code list. | P1 |
| drg_cd | DRG_Code | Payment group for a hospital stay. Present means inpatient. | Both |
| preauth_srvc_seq_nbr | Prior_Authorization_Number | Approval number if the service needed approval first. | P2 |

## Money and outcome (13)

What the plan actually paid after the current vendor's checks. **Line_Paid_Amount is never changed.** It is the baseline for extra savings.

| Raw name | Clean name | What it means | Problem |
|---|---|---|---|
| clm_line_chrg_amnt | Line_Charge_Amount | What the provider billed. | Both |
| clm_line_allow_amt | Line_Allowed_Amount | The most the contract allows. | P2 |
| line_pmnt_amt | Line_Paid_Amount | What the plan actually paid. | P2 |
| den_ind | Denied_Indicator | Y = denied, N = paid. | Both |
| _new_ | Claim_Status_Code | DENIED or PAID. | Both |
| disall_amt | Disallowed_Amount | Amount the plan refused to pay. | P2 |
| non_cvr_amt | Non_Covered_Amount | Services the policy doesn't cover. | P2 |
| copay_amt | Patient_Copay | Fixed amount the patient paid. | P2 |
| coin_amt | Patient_Coinsurance | Percentage share the patient paid. | P2 |
| ded_amt | Patient_Deductible | Amount applied to the deductible. | P2 |
| pat_liab_amt | Patient_Responsibility_Amount | Everything the patient owes. | P2 |
| src_sys_clm_status_cd | Source_Claim_Status_Code | The client's own status code. | P2 |
| chk_dt | Payment_Date | Date the payment went out. | P2 |
