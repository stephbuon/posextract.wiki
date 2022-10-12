A) Have option to get the adjective before the object:

**While undergoing this part of their sentence , they were subjected to a moral discipline to prepare them for the subsequent portions of it**

**By submitting to the deduction he was enabled to count the whole of his previous service from the age of sixteen, so far as it was remunerated from public funds.**

he count whole - > he count whole of his previous service

**In considering the measure, he thought it desirable to draw a broad line of distinction between that part of it which related to the Law of Settlement and Bastardy, and which he would at present abstain from discussing, and the changes which it proposed in the Law of Relief, and the mode in which it was to be administered.**

B) To make more informative, extract item before which even if that item is not a subj

like this example:

"To give an illustration of how far the Department of the Board of Trade was behindhand in information , when the deputation waited upon the Board of Trade in February last , the President was asked whether he had seen a project which had been put forth by the Austrian Government for a new treaty with the Zollverein , and the right hon."

Extract the item before "which" (do this with a regex)

    which put for treaty -> "project-which-put-for-new-treaty"
    which put by Government -> "project-which-put-by-australian-government"

C) Why does "weve" get broken into "we ve"? Is that spaCy or us?

In considering the provisions of this Bill, he would weve for a moment the dispute about the value of Bank-notes, and would ask the gentlemen opposite whether they would not admit that it was at least possible that Bank-notes might be depreciated; that their real value might sink below their nominal?
