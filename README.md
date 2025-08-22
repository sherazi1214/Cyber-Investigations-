# Cyber-Investigations

**English:** Cyber Investigation is the process of identifying, analyzing, collecting, and presenting digital evidence related to cybercrimes like hacking, fraud, or phishing.

**Key Points:**

Crime ko identify karna – kis tarah ka hai.

Evidence ko preserve karna – taake court me valid ho.

Logs, emails, chats aur network data collect karna.

Tools use karna (FTK, EnCase, Autopsy, Wireshark).

Report banana – legal aur technical dono style me.

Court me expert witness ban ke present karna.

**Urdu:** Cyber Investigation ka matlab hai cyber crime (jaise hacking, phishing, fraud) ko trace aur analyze karna, evidence collect karna aur court me present karna.

## Digital Evidence

**English:** Digital evidence is any information or data stored or transmitted in digital form that can prove or disprove a fact in a cyber investigation.

**Urdu:** Digital Evidence ka matlab hai koi bhi electronic data (emails, logs, images, CCTV, USB drives) jo crime ko prove ya disprove kar sakta hai.

**Key Points:**

Integrity maintain karna zaroori hai (data change nahi hona chahiye).

Hash values (MD5, SHA256) banani hoti hain for verification.

Volatile aur Non-volatile dono evidence consider karna.

Sirf properly collected evidence court me accept hota hai.

## eDiscovery

**English:** eDiscovery is the process of identifying, preserving, collecting, and producing electronically stored information (ESI) for legal proceedings.

**Urdu:** eDiscovery ka matlab hai electronic stored data (emails, chat logs, documents) ko collect aur court case me use karna.

**Key Points:**

ESI me aata hai emails, chat logs, documents, DB records.

Process: Identification → Preservation → Collection → Processing → Review → Production.

Mostly corporate fraud aur lawsuits me use hota hai.

## Legal Hold

**English:** A legal hold is a process that an organization uses to preserve all forms of relevant information when litigation is anticipated.

**Urdu:** Legal Hold ka matlab hai jab organization ko lagta hai ke case hone wala hai, to wo employees ko kehti hai data delete na karein aur preserve karein.

**Key Points:**

Employees ko notify kiya jata hai.

Evidence deletion/spoliation rokna.

Legal, IT aur HR team involve hoti hai.

## Evidence Collection

**English**: Evidence collection is the process of gathering digital data using forensic tools and techniques while maintaining its integrity.

**Urdu:** Evidence collection ka matlab hai forensic tools (FTK, EnCase) use karke data ko collect karna aur ensure karna ke wo original aur intact rahe.

**Key Points:**

Forensic tools (FTK Imager, EnCase, Cellebrite) use hote hain.

Bit-by-bit forensic image banti hai (original untouched).

Collection process log hota hai (kisne kab collect kiya).

Chain of custody maintain karna must hai.

## Preservation

**English:** Preservation means keeping digital evidence in its original state without alteration or loss.

**Urdu:** Preservation ka matlab hai evidence ko usi original condition me safe rakhna, bina delete ya modify kiye.

**Methods:**

Write blockers use karna.

Forensic copy banana.

Secure storage me rakhna.

## Order of Volatility

**English:** Order of volatility is the sequence in which evidence should be collected, starting from the most volatile (short-lived) to the least volatile.

**Urdu:** Order of volatility ka matlab hai evidence ko ek order me collect karna – sabse pehle jo jaldi khatam hota hai (RAM, cache) aur phir last me stable data (HDD, backups).

**Order of Volatility (sabse jaldi khatam hone wala pehle):**

CPU cache & registers

RAM (memory)

Network connections

Running processes

Hard drives

USB/External media

Backups & logs (least volatile)

## Chain of Custody

**English:** Chain of custody is a documented process that shows the handling, transfer, and storage of evidence from collection to presentation in court.

**Urdu:** Chain of custody ek documentation trail hai jo batata hai evidence kisne collect kiya, kab aur kahan store kiya, aur court me kaise present kiya.

**Types:**

Physical chain → Devices (HDD, USB, mobile).

Digital chain → Hash values, logs.

Paper trail → Documentation forms.

## Types of Witnesses

**English:** In cyber forensics, witnesses are people who testify in court about evidence. They can be fact, expert, character, chain, or tail witnesses.

**Urdu:** Cyber forensics me witnesses wo log hote hain jo court me testimony dete hain.

**Fact Witness** → jo crime directly dekhta hai.

**Expert Witness** → forensic expert jo explain karta hai.

**Character Witness** → accused ki personality pe testify karta hai.

**Chain Witness** → evidence handle karne wala.

**Tail Witness** → supporting witness (IT staff, guards, juniors).
