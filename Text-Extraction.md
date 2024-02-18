# Text Extraction

This page explains the text extraction pipeline, extraction types, and the outputs.

## Pipeline

Text extraction pipeline consists of three parts: 1) processing an input will text, 2) extracting information from each will sentence in the input will text, and 3) assembling the extractions from each sentence to create a single extraction for the entire will text.

1. Processing an input will text

An input will text should be given in `.txt` format. When an input will text is given, it is read and tokenized into sentences. The sentences are stored in a python list. This process is necessary as our extraction model runs on sentence level. It is done automatically if you run our pipeline by running `main.py`.

2. Extracting information from will sentences

We extract information from each sentence contained in a python list 
We have two text extraction models: classification model and full examples model. 

3. Assembling the extractions to create an extraction for the entire will text

## Extractions

We currently extract 25 types of entities and 20 types of events*. Below are the lists of the extraction types.

- Entities: Testator, Beneficiary, Witness, State, County, Asset, Bond, Executor, Date, Time, Trustee, Will, Codicil, Debt, Expense, Tax, Duty, Right, Condition, Guardian, Trust, Conservator, Affidavit, NotaryPublic, NonBeneficiary
- Events: WillCreation, SignWill, Attestation, Revocation, Codicil, Bequest, Nomination, Disqualification, Renunciation, Death, Probate, Direction, Authorization, Excuse, Give, Notarization, NonProbateInstrumentCreation, Birth, Residual, Removal

\*Note: During the manual annotation process, we also had relations, which were used to mark the relations between the entities. These relations are currently not extracted. If these are needed, we can add them later.

### Entities

- Testator: a person who makes a will
> ex) **I**, **[Person-1]**, domiciled in Memphis, Tennessee, do make, publish and declare this to be **my** Last Will and Testament, hereby revoking all wills and codicils heretofore made by **me**.
- Beneficiary*: a person or entity (e.g., organization) that receives something from a will
> ex) I will, devise and bequeath my house and lot to **[Person-16]** and **[Person-17]**.

\*Note: It is correct that we distinguished between Beneficiary and NamedBeneficiary during the manual annotation process. However, the distinction was removed during the evaluation and the text extraction using LLM (at least for now). The reason for the removal is that the distinction between Beneficiary and NamedBeneficiary is so subtle that it is not certain if the model would learn to distinguish them in the in-context learning setting. We didn't want to add an extra layer of complication from the beginning, but if it turns out that this distinction is necessary, we can add it back.

- Witness: a person witnessing a will
> ex) **We**, **[Person-5]** and **[Person-6]**, **the witnesses**, sign **our** names to this instrument, consisting of four pages, and being first duly sworn do hereby declare to the undersigned authority that the testatrix signs and executes this instrument as her last Will and that she signs it willingly, and that **each of us**, in the presence and hearing of the testatrix, hereby signs this Will as **witness** to the testatrix’s signing, and that to the best of **our** knowledge the testatrix is eighteen (18) years of age or older, of sound mind, and under no constraint of undue influence.
- State: any US state names
> ex) I, [Person-1], domiciled in Memphis, **Tennessee**, do make, publish and declare this to be my Last Will and Testament, hereby revoking all wills and codicils heretofore made by me.
- County: any US county names
> ex) IN WITNESS WHEREOF, I have hereunto signed, published and declared this instrument as my Last Will and Testament, in **Lauderdale County**, Tennessee, on this 12th day of June,
1989
- Asset: any money, personal property, or real estate owned by a testator
> ex) I hereby give, devise and bequeath **all of my property, real, personal or mixed**, to [Person-2], if living at the time of my death.
- Bond: any bonds (usually probate bonds, which is a type of bond ordered and required by a court before they will appoint a person or entity as the personal representative of an estate)
> ex) I name, nominate and appoint my daughter, [Person-3], Executor of this my will and estate, and direct that she be allowed to serve without **bond**.
- Executor: a person who executes a will (=personal representative)
> ex) I name, nominate and appoint **my daughter**, **[Person-3]**, **Executor** of this my will and estate, and direct that **she** be allowed to serve without bond.
- Date: any dates
> ex) IN WITNESS WHEREOF, I have hereunto signed, published and declared this instrument as my Last Will and Testament, in Lauderdale County, Tennessee, **on this 12th day of June, 1989**
- Time: any expression denoting a particular point in time
> ex) I hereby give, devise and bequeath all of my property, real, personal or mixed, to [Person-2], if living **at the time of my death**.
- Trustee: a person who manages a trust
> ex) My entire estate, after payment of debts, taxes and expenses, shall be distributed to **the Trustee** of the Living Trust Agreement of [Person-1], entered into as of this same date of this my Last Will and Testament, to be
administered and distributed under the terms of the trust created in the said Living Trust Agreement of [Person-1].
- Will: a legal document containing a person’s wishes regarding the disposal of one’s asset after death
> ex) I, [Person-1], domiciled in Memphis, Tennessee, do make, publish and declare **this** to be **my Last Will and Testament**, hereby revoking **all wills** and codicils heretofore made by me.
- Codicil: a testamentary or supplementary document that modifies or revokes a will or part of a will
> ex) I, [Person-1], domiciled in Memphis, Tennessee, do make, publish and declare this to be my Last Will and Testament, hereby revoking
all wills and **codicils** heretofore made by me.
- Debt: any debts
> ex) I direct my Executor to pay **all my just debts** and all funeral expenses, which shall be probated, registered and allowed against my estate, as soon after my death as can conveniently be done.
- Expense: any expenses
> ex) I direct my Executor to pay all my just debts and **all funeral expenses**, which shall be probated, registered and allowed against
my estate, as soon after my death as can conveniently be done
- Tax: any taxes
> ex) I authorize my personal representative to pay from my general estate any interest which may accrue on debts or **taxes** due from my estate.
- Duty: any duty directed by a testator to fiduciaries (e.g., executors, trustees, guardians, or conservators)
> ex) I direct my Executor **to pay all my just debts and all funeral expenses**, which shall be probated, registered and allowed against
my estate, as soon after my death as can conveniently be done.
- Right: any rights authorized by a testator to fiduciaries (e.g., executors, trustees, guardians, or conservators)
> ex) My personal representative shall have **the authority and discretion to buy or to sell or lease real property or any interest in real property which I may have and to use and apply the proceeds from a sale or lease to the payment of debts, taxes, and expenses
of administration of my estate and may generally treat real property the same as personalty**.
- Condition: a condition under which an event (e.g., will execution, bequest, etc.) occurs
> ex) I hereby give, devise and bequeath all of my property, real, personal or mixed, to [Person-2], if living at the time of my death.
- Guardian: a person who has a legal right and responsibility of taking care of someone who cannot takes care of themselves (usually a minor or an legally incompetent person)
> ex) If my personal representative determines that income or principal is payable to a minor or to a person under mental or physical disability, whether or not adjudicated, then my fiduciary shall have the discretion to either make payments directly to the beneficiary, to **the legally appointed guardian** or conservator, or to distribute and pay such amounts directly for the benefit of such beneficiary.
- Trust: a fiduciary arrangement that allows a trustee to hold assets on behalf of a beneficiary
> ex) I give, devise and bequeath the sum of five thousand dollars ($5,000.00) to my greatgrandson [Person-11] to be held in **trust** for his future use and benefit until he reaches the age of twenty-five (25).
- Conservator: a person who handles the financial and personal affairs who cannot handles such affairs by themselves (usually a minor or
an legally incompetent person)
> ex) If my personal representative determines that income or principal is payable to a minor or to a person under mental or physical disability, whether or not adjudicated, then my fiduciary shall have the discretion to either make payments directly to the beneficiary, to the legally appointed guardian or **conservator**, or to distribute and pay such amounts directly for the benefit of such beneficiary.
- Affidavit: a legal statement sworn and signed by a testator and witnesses to confirm the validity of a will. It is usually attached to a will.
> ex) IN WITNESS WHEREOF, I have executed this my Last Will at Ripley, Tennessee this 13th day of September, 2001 and request the attesting witnesses to make **the Affidavit** set out below.
- NotaryPublic: a person who is authorized by state government to witness the signing of important documents and administer oaths
> ex) Sworn to and subscribed before **me** on this, the 7th day of April, 1990.
- NonBeneficiary: a person who is excluded from being beneficiary
> ex) In the event that **any other person or persons other than those herein named as my heirs** should seek to inherit from me and establish a right to so inherit by a final Decree of the Court of competent jurisdiction, then, in such event, I give and bequeath unto **such person or persons**, nothing.

### Events
- WillCreation: 
- SignWill: 
- Attestation: 
- Revocation: 
- Codicil: 
- Bequest: an event in which a testator bequeath asset to a beneficiary
```
ex) I hereby give, devise and bequeath all of my property, real, personal or mixed, to [Person-2], if living at the time of my death.

- Testator: "I"
- Asset: "all of my property, real, personal or mixed"
- Beneficiary: "[Person-2]"
- Condition: "if living at the time of my death"
```
- Nomination
- Disqualification
- Renunciation
- Death
- Probate
- Direction
- Authorization
- Excuse
- Give
- Notarization
- NonProbateInstrumentCreation
- Birth
- Residual
- Removal

## Output

