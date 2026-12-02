# Meeting Transcription

**Context:** Technical review and presentation alignment regarding Mainframe to Cloud/Distributed (Snowflake, Postgres, AWS) data pipeline modernization, testing phases, and performance optimization.

---

**Speaker 1:** How are you?

**Speaker 2:** Yeah, fine, fine.

**Speaker 1:** Okay. You want to open the presentation?

**Speaker 2:** Um, you mean open and share it, right? I'll do it.

**Speaker 1:** Yeah, yeah, yeah. Okay. Let's keep it open.

**Speaker 2:** Mm-hmm. This is not—okay. Yeah.

**Speaker 1:** Okay, um... So you have got that—okay, let's get this also ready.

**Speaker 2:** I will keep this on also. Okay. So...

**Speaker 1:** Can you go back to that notes?

**Speaker 2:** In... this like... Oh, okay.

**Speaker 1:** Okay, what is here? Uh, the action listing... [inaudible]

**Speaker 1:** The name needs to be changed, right?

**Speaker 2:** Yeah, uh, yeah, something like that. I have created like—what is it—just created something like this. Uh, we can edit it here and use that. Okay. I just expanded the same those points so we can have the—enter the response here and we can use that, uh, use Copilot to work on it, something like that.

**Speaker 1:** Hey, got it. Okay. So this is—there is no change here. We can keep it as it is. And overspend, that is fine. No changes to be done. This one we will do at the last. Okay. And...

**Speaker 2:** Yeah, content in the sense, what are the things we can add?

**Speaker 1:** Um, provided... Okay, what is that? Where is that? Show me that on the presentation. What, which content you are looking?

**Speaker 2:** Content is... Here, uh, for unit test, what kind of data needs to be added?

**Speaker 1:** Uh, he said, right? I mean, I mean, he said like mostly that whatever we faced, right? Other than the... [inaudible] Confidence page, the issues that we faced...

**Speaker 2:** Okay, that is in the prod parallel, right?

**Speaker 1:** Correct.

**Speaker 2:** We can add it in the prod parallel. I'll add that, uh, as a finding, something like that. Uh, for end-to-end, uh, any integration issues we faced or, uh, something like that, should we mention those?

**Speaker 1:** Okay. So unit test we did at the component level. Let's go step by step. Let's come down.

**Speaker 2:** Okay. Yeah.

**Speaker 1:** Come down. Yeah, this. So this one, uh... Okay. Component level testing. That's what we did here.

**Speaker 2:** Yeah. In component level... First, we started with, um, like, uh, in procurement and validation. So, before prod parallel, did we face any issues, uh, connecting with Snowflake or...?

**Speaker 1:** Yeah, yeah. So those, you know, that, uh, connecting to the Snowflake... That service account, uh, right?

**Speaker 2:** Uh-huh.

**Speaker 1:** That ID and password service account was not... Um, so this is when we figured out that we need more profiles that need to be added to the service account...

**Speaker 2:** Okay.

**Speaker 1:** ...to get the data. Right? So... That's when we figured out.

**Speaker 2:** Okay.

**Speaker 1:** We said, okay, this—this you are getting less number of records from our query, whatever we have.

**Speaker 2:** Okay.

**Speaker 1:** Right? So, that's one thing. Service account itself was not working, right? So we figured out why it was not working.

**Speaker 2:** Mm-hmm. Where there we figured out like a service account, uh, uh, need to be set up. Additional profiles were needed to access the data. And after that, during validation, um, any issues we faced, um...?

**Speaker 1:** No, no, no. This unit test was just to make sure, you know, the component is working as expected.

**Speaker 2:** Okay. Uh-huh.

**Speaker 1:** Nothing. We didn't—we didn't look at, uh, you know, the functional...

**Speaker 2:** Okay.

**Speaker 1:** ...as such.

**Speaker 2:** Okay, okay.

**Speaker 1:** So we said, okay, this is what the input is coming, this output we are getting, is it working fine or not?

**Speaker 2:** Mm-hmm.

**Speaker 1:** Right? That's what we said. And then the next step was like, okay fine, now all the components are working. Let's see end-to-end testing. When we try to, you know, uh, simulate, uh, try to simulate, um, day processing, right? And that's when we got the, uh, daily processing and monthly processing, what needs to be done... Um, and then what happens if the—if the files did not come? That's when we—we were trying to figure out, right? The files if...

**Speaker 2:** Mm-hmm.

**Speaker 1:** ...come in late, or files did not come. If FPRS file did not come, Fini files did not come. What do we do?

**Speaker 2:** Okay. We can mention about the reuse, uh...

**Speaker 1:** Uh, exactly.

**Speaker 2:** ...reuse logics in this end-to-end part. Okay.

**Speaker 1:** Yeah, yeah.

**Speaker 2:** And... Okay. Reuse parts and aggregation...

**Speaker 1:** That's also—I mean, this is what, right? In end-to-end only we came to know like the triggers...

**Speaker 2:** Mm-hmm.

**Speaker 1:** ...right? So triggers were not set properly. We figured out...

**Speaker 2:** Yeah.

**Speaker 1:** ...the triggers.

**Speaker 2:** Okay.

**Speaker 1:** Right? All the three—all the three markers, right?

**Speaker 2:** Uh, yeah, we—we decided which—which are the, uh, deciding factors for triggering each stages and...

**Speaker 1:** Correct.

**Speaker 2:** ...integrated them. Okay, we can mention about that.

**Speaker 1:** Yeah, that's what we did in end-to-end run. So we made sure that our things are working fine. Right?

**Speaker 2:** During end-to-end, we can say that we, um, we picked a few test accounts and, uh, made sure that the formats, uh, and, uh, core logics were working fine or not.

**Speaker 1:** Correct, correct. So why don't you mention that for, um, month-end processing, right? That, uh, data load also we did. We—we tested out the data loading also, right?

**Speaker 2:** Yeah, loading part.

**Speaker 1:** One-time data—one-time data load. And made sure that, uh, you know, that, uh, part worked and then it got inserted to database as expected.

**Speaker 2:** Mm-hmm. Yes, I will do that. Okay. We can mention those things. Uh-huh.

**Speaker 1:** Right.

**Speaker 2:** Yeah.

**Speaker 1:** So, yeah. I mean, yeah, even in prod we did that, and then, uh, the way we validated how the data is proper, we had to write a process to compare those two.

**Speaker 2:** Yeah, that is in the prod parallel, right?

**Speaker 1:** No, no, no. For the data itself, for one-time data load also we made sure the data is proper. Correct. The data flows—we had a—we had set up everything.

**Speaker 2:** The thing was, uh, since, uh, the in—in the UAT, uh, the CAM didn't have proper data, we did—we started using prod parallel so that, uh, yeah, everything...

**Speaker 1:** Yeah.

**Speaker 2:** ...everything represents the same as in production, and we compared whether any changes are there. We compared, uh, at each and every account level, at household level, and tried to match everything as it is in the current mainframe production.

**Speaker 1:** That's the past production. Can you go to slide one?

**Speaker 2:** Yeah.

**Speaker 1:** Okay. Okay. This is where we stopped. Uh, click on the commissions.

**Speaker 2:** Okay.

**Speaker 1:** Okay, what are you guys saying here? CAM is actually what?

**Speaker 2:** What we are saying is, uh, yeah, actually in mainframe, the commission part is also handled—commission schedule part is handled in, uh, mainframe, right? By our application. Now, we are going to decouple it and provide it to the CAM itself. I think on Friday you mentioned about it, like, um...

**Speaker 1:** Right, right. Got it, got it. Okay, so... What is that? Discussion, CAM ownership, and then you put interface to decide. What—what do you mean by that?

**Speaker 2:** Uh, CAM, uh, it is yet to be confirmed, right? Uh, okay, the—this one. Okay, this one is, uh, like for my understanding only, where—where I have to make changes to make the, uh, slide get updated. That, uh...

**Speaker 1:** Okay. So this will not be there in the final...

**Speaker 2:** No, it won't be there. I'll remove those things. At the—even in the first slide, right? Here also those things—these things and all, it will get removed. This, uh, two minute, three minute—these are just for our conversation, how much time it might take.

**Speaker 1:** Okay, go to the slide one. Yeah. See, same thing on fee calculation, right?

**Speaker 2:** Oh yeah, in fee calculation also, these tags I'll remove them.

**Speaker 1:** Okay. One minute, let's... Uh, fees. For example, why did you put "for example" there?

**Speaker 2:** This "to confirm" it will be there, right? Owner has to confirm. It is yet open. It's not...

**Speaker 1:** No, no, no, no, no. Not at all. The first line...

**Speaker 2:** Okay. Yeah.

**Speaker 1:** ...fee schedules, for example, the debit card fee schedule. What do you mean by that?

**Speaker 2:** Uh, I thought, uh, like, um, there will be fee schedule—okay, this is not about that, right? I'll—I'll change it.

**Speaker 1:** No, no, no. Don't put that "for example," take out "for example." It's for debit card.

**Speaker 2:** Okay.

**Speaker 1:** Okay? Uh, and you know about that. The whole thing already. So, on the...

**Speaker 2:** Fee schedule in the sense, this is for, uh, this is what fee? Uh, commission fees or...?

**Speaker 1:** It's for—no, no, no. This is for debit card, um, what do you call that? Uh, shit. They will, uh, give it—give the fee back to you, right? Um, like I'm not getting the name. Um... When you do a transaction, right? Debit card, they put a fee...

**Speaker 2:** Reconciliation?

**Speaker 1:** ...fee—no, no, no. No.

**Speaker 2:** Okay.

**Speaker 1:** It's not. So you go to—you use your Standard Chartered bank in other ATMs, they will put a—they will put an, uh, fee on that transaction.

**Speaker 2:** Okay.

**Speaker 1:** Right? Later on, they will take it out.

**Speaker 2:** Okay.

**Speaker 1:** That fee. Like this is that fee. Mm-hmm. One minute, I will give you that name. I forgot—totally forgot that name. Right now...

**Speaker 2:** I—I was like, uh, okay, fine, debit card—it's related to debit card, right? So I thought, let's keep it as debit card fee.

**Speaker 1:** Yeah, it's—it's not debit card fee. It is reversal of that fee what we put, what we, uh, apply on those cards.

**Speaker 2:** Okay, okay.

**Speaker 1:** As a consumer, if you go and...

**Speaker 2:** Reimbursement or something like that?

**Speaker 1:** It's—it's reimbursement. Reimbursement schedules.

**Speaker 2:** Okay. Okay, this is reimbursement—debit card reimbursement fee schedule. Should I mention it or shall I just avoid it?

**Speaker 1:** Just avoid it. And everyone knows it. Just say debit card fee schedule.

**Speaker 2:** Okay. I'll remove it.

**Speaker 1:** If not, as if the P1—P1 in team takes it and models it. It's only for us. Okay. Okay, go to the next one. Okay, here you just make it as risk tier related use case.

**Speaker 2:** Okay.

**Speaker 1:** Don't make it as a tier.

**Speaker 2:** Tier. Risk tier. Okay.

**Speaker 1:** Risk tier. Risk tier. Okay. And take out that entitlement. What do you mean by risk tier?

**Speaker 2:** It will be RISK—risk tier related, uh, use cases. Okay.

**Speaker 1:** Uh, take out that entitlement. Actually entitlement is a different thing altogether.

**Speaker 2:** Okay. Okay. So, should I mention about entitlement or remove it itself? Like add another card for entitlement?

**Speaker 1:** No need.

**Speaker 2:** No.

**Speaker 1:** You have to take it out.

**Speaker 2:** Okay. We'll take out the entitlement.

**Speaker 1:** Uh, make it as risk tier. Uh, also as it is already correct. Uh, with modeling, you... Yeah. You need household value as an input, where at tier is determined. Mm-hmm. Okay. Okay. Uh, asset value...

**Speaker 2:** In mainframe, it was like that. Now we will give the asset values and the tier logic has to be done by the owner.

**Speaker 1:** We are the owners of this.

**Speaker 2:** So, we will be doing the tier logic in future, or...?

**Speaker 1:** Um, there is—no, there is a different plan altogether for this. As of now, we are not going to modernize it.

**Speaker 2:** Okay.

**Speaker 1:** The only thing what we are doing is we—whatever the risk tier calculated, that is sitting on the, uh, DynamoDB, right? Right now. No, the Postgres.

**Speaker 2:** Oh, Postgres. Yeah.

**Speaker 1:** Is it Postgres? Yeah, it's in the Postgres. Mm-hmm. Um, so one, we have APIs for that. That's what we have done.

**Speaker 2:** Okay, okay. It is already done in a separate, uh, process.

**Speaker 1:** All right. So we have not modernized this. What we have done is whatever the risk tier calculation is done on each of the household accounts...

**Speaker 2:** Okay.

**Speaker 1:** ...that get moved onto, uh, Postgres tables.

**Speaker 2:** Okay.

**Speaker 1:** Um, from there, that is accessed through this tier API and whole period API.

**Speaker 2:** Okay.

**Speaker 1:** Okay?

**Speaker 2:** Okay.

**Speaker 1:** So, there is one more work that is coming up, okay? So, um, right now, uh, there's a Mawu view on mainframe, which is accessed by, uh, security API, okay?

**Speaker 2:** Okay.

**Speaker 1:** So that security API is accessed by five different consumers. Okay? This is like, uh, FBRS, Fini, whatever the Mawu view, that actually provides risk tiers. It also provides risk tiers, with only difference that Mawu view and the risk tier API we have is Mawu view provides risk tiers for non-PI accounts, which we pull out from CAM.

**Speaker 2:** Okay.

**Speaker 1:** Okay? So, that is going to be some work for you coming up.

**Speaker 2:** Okay.

**Speaker 1:** You might have to integrate our, uh, risk tier API with the Mawu view.

**Speaker 2:** Okay.

**Speaker 1:** So that we will take out all the consumers from that legacy, uh, security, uh, API and directly ask them to consume our API. Okay?

**Speaker 2:** Oh...

**Speaker 1:** You're getting what I'm saying?

**Speaker 2:** Okay.

**Speaker 1:** But that's—I just wanted to let you know because it is not related to the presentation, but that's what—some work.

**Speaker 2:** Okay, understood. So, okay, it is going to be done in another path.

**Speaker 1:** Yes, it is going to be done in another path, and um... Okay. Take—maybe... In just in the format of this... Avoid to make maybe not like this. Okay, uh, take that out.

**Speaker 2:** Okay, I'll do that.

**Speaker 1:** Don't say that in this one, no, uh, um... Yeah, uh... Yeah, that's what you have to write now on this slide. Mm-hmm. Um, instead of how assets are used, assets are not getting used in this one right now.

**Speaker 2:** Okay.

**Speaker 1:** What we are doing is the risk tier calculated on the mainframe is moved onto, um, Postgres, and we have APIs which access those risk tiers.

**Speaker 2:** Okay.

**Speaker 1:** Okay, so this needs to be changed.

**Speaker 2:** Okay, I'll—I'll make the change.

**Speaker 1:** Okay. Go to the next one.

**Speaker 2:** So, this is, uh, from monolithic to...

**Speaker 1:** Monolithic to—okay, asset aggregation, commission. Change it to risk tier.

**Speaker 2:** Okay, I'll remove that. Yeah, I'll make it as risk tier. Okay.

**Speaker 1:** Okay. Okay. Close this one, and let's go to slide two.

**Speaker 2:** Okay. So the name is fine, right, for slide one?

**Speaker 1:** Yeah, yeah, that's fine.

**Speaker 2:** Those are the... Okay.

**Speaker 1:** Yeah, yeah, yeah. Okay, so what were we...

**Speaker 2:** For second slide, I think, uh, we can make it as, um... Um, we can say some—something related input or something else, identify modernized data sources or...

**Speaker 1:** No, go open the slide what we are putting next.

**Speaker 2:** Okay, understood.

**Speaker 1:** Okay. Okay, um... Click on the "trace legacy use" what we are putting on. Click on that. First box, "trace legacy use," yeah. Okay. What we are doing here?

**Speaker 2:** Um, in, uh, mainframe, we first started, uh, looking into the process and captured the logics. So...

**Speaker 1:** Okay, okay. Where we started...

**Speaker 2:** Mm-hmm.

**Speaker 1:** ...analyzing how the monolithic process actually works. Functions reviewed: commission, fee, tier, entitlement, all bound to depend on the data assets. Okay. Uh, what do you mean by "people we followed with producers sending feeds and consumers making output"? Oh, they did not move to the exact data needed on... Okay. "Brokerage report history." Why did it—why the brokerage report is surprising? File need lot of logic.

**Speaker 2:** Sir, your voice is breaking.

**Speaker 1:** No, no, what is the file—file... No, no, the brokerage report history. Uh, you were saying that the main file that CAM used to send—

**Speaker 2:** Yeah, CAM file.

**Speaker 1:** —that's what you meant?

**Speaker 2:** Uh-huh.

**Speaker 1:** Okay. Okay. Uh, okay. Okay, "outcomes: a clear list of data elements needed and the ones we were not data getting." "The ones you were not getting." Okay, what do you mean by "outcome: a clear list of the data elements needed"? Okay, so we got to know all the elements. So...

**Speaker 2:** Yeah, like, uh, which are the elements we—uh, source files we have and which we don't have directly in hand for our modernization. Like we just listed those.

**Speaker 1:** Um, okay. So you mean to say, um, let's say there were three major inputs for this process, correct?

**Speaker 2:** Uh-huh.

**Speaker 1:** Your FBRS, Fini, and your CAM.

**Speaker 2:** Yeah.

**Speaker 1:** Brokerage. Right? So, with this exercise, they're saying the outcome was did you find out whether the same thing exists on the distributed side or what was the outcome?

**Speaker 2:** Yeah, distributed side, which are already present directly for our consumption, which are not directly present and we have to do other, um, workarounds to get the inputs.

**Speaker 1:** Okay, um... Yeah, you are partly right because, um, the data was there for the CAM file in record history Snowflake, but it was scattered all over the place. Right?

**Speaker 2:** Uh-huh, yeah.

**Speaker 1:** That's what happened, right? We had to...

**Speaker 2:** Yeah, yeah, in—in mainframe, CAM, uh, is the one which will gather everything and share...

**Speaker 1:** Yeah.

**Speaker 2:** ...the single file. But in distribution, we have to do it by ourselves.

**Speaker 1:** Yes, I think we should mention, uh, the coordination with the Snowflake team, how they helped us here.

**Speaker 2:** So...

**Speaker 1:** Okay? And then the—and then the work with Fini folks, so...

**Speaker 2:** So, I can mention the same in the "trace legacy use" itself, or we can rephrase it some—somewhat like, uh...

**Speaker 1:** Okay, what is the next step what we are putting? Step three.

**Speaker 2:** Okay, next step is, uh, the sources. Based on that, we decided the...

**Speaker 1:** Yeah, maybe here you might have to put, right?

**Speaker 2:** Okay.

**Speaker 1:** What do you think? What do you think?

**Speaker 2:** Yeah, uh, this is to understand whether it is there or not, to, um, like this is the outcome. Based on this outcome, we started working on the sources.

**Speaker 1:** Correct. So that we maybe we should put here.

**Speaker 2:** Okay.

**Speaker 1:** Uh, okay. Okay. Um... Good. Okay, what is the next step we are putting? Let's show me that one.

**Speaker 2:** Next is the semantics. Like, um, after—even after recognizing the sources, it's, um, uh, layout, those, uh, details are like the—uh, what to say, uh...

**Speaker 1:** Uh-huh.

**Speaker 2:** ...the data is not readily present for us to consume. We—what are the workarounds we did.

**Speaker 1:** Mm. Yeah. Yeah.

**Speaker 2:** Like we—we did multiple iterations, uh, with RH team to align. Um, you actually had so many calls, right?

**Speaker 1:** Yes, yes, yes. Yeah. Yeah, yeah. Yeah.

**Speaker 2:** So I just mentioned that. I thought of mentioning that one.

**Speaker 1:** Yeah. Yeah, okay. So we can—okay, align. Okay. Okay.

**Speaker 2:** This one I think we can, uh, ignore. I'll—at the last I'll open the things.

**Speaker 1:** That one what we did was, um, I can tell you, what we did in that part is we asked, uh, we wrote a query, right? We asked record history query...

**Speaker 2:** Mm-hmm.

**Speaker 1:** ...right?

**Speaker 2:** Yeah.

**Speaker 1:** Then we asked them to run that query in production. Okay? We asked them to run them in production. Uh, we got those data and then we got the mainframe file. We compared it actually.

**Speaker 2:** Oh, in the initial stage itself we did the...

**Speaker 1:** Yeah, the inputs has to match, right?

**Speaker 2:** Okay, okay.

**Speaker 1:** Input has to match. So without the input seeing, the input will process will fail, right?

**Speaker 2:** Yeah.

**Speaker 1:** So that's what we did. Yeah, we wrote that first query, and then we asked them to run it on production. It took almost, uh, yeah, 70 million accounts, out of which we compared 40 million accounts records.

**Speaker 2:** Okay.

**Speaker 1:** We did—we did—we did create a process on mainframe to compare.

**Speaker 2:** Okay.

**Speaker 1:** So that we maybe we were sure that whatever the input we have was perfect. Okay? That's the evidence. That is what we might have to tell. And excuse me. Okay, next. What is the next step?

**Speaker 2:** Uh, last, uh, the validation.

**Speaker 1:** So here you're saying, once we got everything, once where everything was done, then we started...

**Speaker 2:** Yeah, so we decided to keep a gate and, uh, based on that only...

**Speaker 1:** One minute, hold on. Give me a second, someone's here.

**Speaker 1:** Validate inputs—what are you trying to tell here? "Each field is validated with... application..."

**Speaker 2:** Like, uh, we—we then started, uh, working on validation part. Uh, since—since we are not, uh, doing the same logic as mainframe, right? Already the feed has been validated and, uh, fed to us. Now we have to work on how the feed has to be validated on a daily basis.

**Speaker 1:** Can you close this? Okay. Close it for a minute. Okay.

**Speaker 2:** Okay.

**Speaker 1:** What is this validate then? How is this defined?

**Speaker 2:** Uh, this is—this is as-is process right now, uh, in distribution side.

**Speaker 1:** Okay, I feel this one what you put, right, this "acquire validate," this first box...

**Speaker 2:** Yeah.

**Speaker 1:** ...is same as your last box in the previous...

**Speaker 2:** Uh, yeah. I thought of mentioning it as a process before we started implementing. So we can remove it, uh, if needed.

**Speaker 1:** Okay. I feel—okay, I think that it looks like similar to me.

**Speaker 2:** Yeah, yeah. Uh...

**Speaker 1:** This is also—you're saying the same...

**Speaker 2:** It is similar only. Um... We can remove it instead of repeating it. That's fine.

**Speaker 1:** Go to the previous slide. Let's see what we can tell. The first three boxes. No, no, previous slide.

**Speaker 2:** Previous, okay.

**Speaker 1:** So if you take these three boxes...

**Speaker 2:** Mm-hmm.

**Speaker 1:** ...what does it represent?

**Speaker 2:** Okay, first one is, uh, like, uh, this is how we, uh, decided whether, uh, the existing data can be used or not, and then we decided the sources of those data. Even after, uh, reaching out the sources, we had to do some, uh, alterations or workarounds to consume the sources. So those are the three parts.

**Speaker 1:** Mm. Okay. Uh, mm, okay. So basically getting our data ready for ingestion into the new process. Right?

**Speaker 2:** Yeah.

**Speaker 1:** So getting—getting data ready to be consumed by your new process.

**Speaker 2:** Yeah, getting data ready or, uh, okay.

**Speaker 1:** No, no, I'm just thinking...

**Speaker 2:** Something like... We can mention something like "data source designing" or... We can mention something like "data source design decision" or... Because Ranjith also said that this is a design part only.

**Speaker 1:** Yeah, what is the comment that you got for this slide?

**Speaker 2:** Comment, right? It says "slide two is confusing. The boundary already defines the input, and it has to be reframed around modernized data sources."

**Speaker 1:** Okay. Okay. Okay.

**Speaker 2:** Or we can make it as like "data source modernization," something like that.

**Speaker 1:** No, no, no, no, no. Okay, this will be basically, um, identify and validate data for modernized process. Modernized, uh, data source, right?

**Speaker 2:** Mm-hmm, yeah. I just, uh, rephrased it something like "concentrating on data before moving into logic."

**Speaker 1:** Got it.

**Speaker 2:** Like ensuring the inputs are equivalent to the existing process.

**Speaker 1:** We can say "modernized data source design." That also works. "Modernized data source, uh, identification and design."

**Speaker 2:** Okay.

**Speaker 1:** So basically we are saying this is the data source for modernized process.

**Speaker 2:** Yeah.

**Speaker 1:** Okay, let's keep it like that. Let's go. And that "validate feeds" you might have to think through it.

**Speaker 2:** Yeah, I'll remove it anyway, that's not a problem. Thought of, uh, seeing a story and connecting to the next slide. But yeah, this is a repetition only. We can remove it. This is fine, right?

**Speaker 1:** Three different checks, not one in parity... Same meaning as a correct... Rules space accomplished in... What do you mean by "rules space"? That is... Okay. Okay.

**Speaker 2:** So at end of—end of this process, uh, these were in hand.

**Speaker 1:** How did you have output reconciliation in hand by the end of this process?

**Speaker 2:** Yeah, not at this stage, right?

**Speaker 1:** Once, you know, your input parity makes sense at this point of time, you made sure whatever you had...

**Speaker 2:** Or we can—I'll remove this, uh, remove this part itself, and we can name the, uh, slide as "input parity," right? That will work. Will that work?

**Speaker 1:** Mm, maybe. Yeah. That's a good idea. You can take your—yep. Okay. So, okay, let's go to the next slide.

**Speaker 2:** Okay.

**Speaker 1:** "Build a repeatable..." That one you need to change.

**Speaker 2:** Yeah.

**Speaker 1:** Okay, so this "acquire and validate," okay, so we got all the data what we required, needed. So we said "acquire and validate." Click on that. Okay. Then we got that "transform using..." Okay.

**Speaker 2:** This is something like a end-to-end flow, representing...

**Speaker 1:** Yeah, I got it. Yeah, click that, click that. But what we learned in this part?

**Speaker 2:** What is it?

**Speaker 1:** What did we learn?

**Speaker 2:** What did we move in the sense? I didn't get it.

**Speaker 1:** No, no, what did we learn? What—what was our learning in this part, in this slide?

**Speaker 2:** Okay, learning...

**Speaker 1:** See, in the previous slides—in the previous slide you can say we learned how the data was on mainframe...

**Speaker 2:** Here, uh, learning in the sense... Okay. We can say that, uh, in mainframe, everything, uh, were fed as a single feed, right? Here, we need to...

**Speaker 1:** Who said? No, it is not like that. See, see... We also have three different feeds on mainframe.

**Speaker 2:** Oh, okay, okay. So I don't know what is the learning here then.

**Speaker 1:** Learning, what you can say is like, you know, um... Uh, maybe from a technology perspective, from, um... Things that we decided. We have to go to Postgres, we have to go to ISL, maybe those things. Um, and then we—EventBridge, that was something which we did not know, right?

**Speaker 2:** Okay.

**Speaker 1:** Which was—yeah, I mean, EventBridge was new. We learned that.

**Speaker 2:** Okay.

**Speaker 1:** And then SNS notifications. Just... Okay. Trace—okay, go—go there.

**Speaker 2:** So these are the challenges and learnings, something like that. Um, it's—it's not the same semantics, so it was a complex feed. So what we did to mitigate it is we—we got a confirmation from each source that it is ready, and then we started working on it on a daily...

**Speaker 1:** Correct, correct, correct, correct. Yeah, yeah.

**Speaker 2:** So this—these three cards are like what challenge we faced and what are the actions we took to...

**Speaker 1:** Okay. Okay, let's—let's go above. Let's come later to this. Let's first go here.

**Speaker 2:** Oh, you were—you were saying about the learning, right? So I just, uh, put the end-to-end here and then learning here.

**Speaker 1:** Mm, okay, got it what you're saying. Okay. Okay, this completely shows...

**Speaker 2:** And the—once the aggregation trigger is here, so from the trigger, the next process starts.

**Speaker 1:** I think you worked more on this, uh, load staging, pre-batch processing...

**Speaker 2:** Yeah, it's not like we need to show this and all. Um, if they ask about...

**Speaker 1:** No, no, no. We have to put your learnings here. Right? So it was not easy to get all these things done. Right?

**Speaker 2:** You mean, uh, the integrating each and every component...

**Speaker 1:** No, I meant to say the challenges we faced, right? Why—why did you go for pre-batch processor? You could have actually taken from load staging directly into...

**Speaker 2:** Okay, okay.

**Speaker 1:** ...the stored procedure. We went with that all those logic, right? You said okay...

**Speaker 2:** Yeah, we revisited everything. Uh-huh. Okay, okay. I get it.

**Speaker 1:** That is missing. This is...

**Speaker 2:** Yeah, we need to...

**Speaker 1:** We—you have to put those things.

**Speaker 2:** Okay, okay. Okay. After loading it, why we needed pre-batch processing? Uh-huh, yeah.

**Speaker 1:** Yeah, I mean what the tweak we faced, we did run it...

**Speaker 2:** Yeah, the staging—yeah, since the, uh, volume is so high, uh, we need to alter the, um, what to say, the indexing of the staging tables before and after loading to optimize, uh...

**Speaker 1:** Yes, that—that is the...

**Speaker 2:** ...the read/write processes.

**Speaker 1:** Okay. Yeah, so first say that we tried with directly loading, it was taking so long.

**Speaker 2:** Yeah, initially it was taking more than eight hours, uh, to...

**Speaker 1:** Yes.

**Speaker 2:** ...consume the whole, uh, batch. Now it is taking around one hour.

**Speaker 1:** Correct. So that has to come out. Why did we put this pre-batch?

**Speaker 2:** Okay, got it. So these—these things—a pre-batch, stored procedure, and, uh, everything will—it is... Okay, we can mention that.

**Speaker 1:** Okay. That—that I don't—I don't—we don't need to show this inside pre-batch and all.

**Speaker 2:** Yeah, that is not needed. If at all someone asks, we can click it and show.

**Speaker 1:** Yeah. Yeah, but here that has to come out in the previous...

**Speaker 2:** Yeah, understood, understood.

**Speaker 1:** Okay. Because that is major work, uh, you spent a lot of time there.

**Speaker 2:** Uh-huh. Yeah, we—we iterated around more than, like, nine, ten times.

**Speaker 1:** Yeah, and tell that you worked with Prithvi, right?

**Speaker 2:** Yeah.

**Speaker 1:** On that. That has to come out.

**Speaker 2:** Okay, with, uh...

**Speaker 1:** You got the support. You got their support.

**Speaker 2:** Designed—yeah, architect, we—we were having multiple iterations based on inputs from architect and also DBA. Okay, architect said about the—he made sure, um, the security perspective and also the transaction—maintaining the batch transaction without losing any data. So those inputs were provided by the architect. And the feasibility, the reality of how the, uh, systems are and what—what are the possible provisions provided by our infrastructure were provided by the DBA. So we have to go to and fro and, uh, do multiple iterations and arrive at a solution of using a pre-batch, post-batch, and, uh, stored procedures to consume it.

**Speaker 1:** Correct.

**Speaker 2:** Okay, okay.

**Speaker 1:** Correct, correct, correct. That has to come out. Why we have went through all this, because huge amount of data.

**Speaker 2:** Yeah, understood.

**Speaker 1:** So you should say that, yeah, we did try without this flow. We ended up eight hours. That's when we went back with architects, went with—spoke with DBAs and then came with this flow.

**Speaker 2:** Before optimization, even with, uh, dedicated resources, that is dedicated DBA servers, uh, RAM, CPU, and everything were dedicated completely. Even with such kind of resource, we—we faced more than eight hours of processing time consuming—consuming process. So now, even with a serverless, uh, kind of resource, we can complete it within, uh, like one or one and a half hours maximum, uh, month-end process.

**Speaker 1:** Yeah, yeah, that has to come out. Okay, Karthik? Go back.

**Speaker 2:** Okay. I get it.

**Speaker 1:** Go back, go back. Okay, so that's the flow.

**Speaker 2:** This part is over. Um, summary is for reporting process. So, uh, end of, uh, end of the day, it will have all the, uh, major logs and, uh, technical details which is needed for debugging, um, the business, uh, logic, whether if any issues are there or not. We can—once a consolidated report will be, uh, archived into the—in the S3, so whenever we need, we can go and look back on a particular day and understand what happened on that date.

**Speaker 1:** Can you link to that report? So that we can show it to them?

**Speaker 2:** Okay. A sample report.

**Speaker 1:** Okay, a sample report. And also, why there is no comparison thing is not coming out here?

**Speaker 2:** Uh, comparison...

**Speaker 1:** Final comparison.

**Speaker 2:** Uh, actually, I just mentioned it as a reconciliation process.

**Speaker 1:** That was a big thing.

**Speaker 2:** Okay.

**Speaker 1:** Everyone worked a lot on it, so that has to come out.

**Speaker 2:** It happens in the comparison part—happens here, uh...

**Speaker 1:** In the conference...

**Speaker 2:** Yeah, in the next slide, in production—parallel production, comparison came. Yeah, we can, uh, have it as a separate highlight itself.

**Speaker 1:** Yeah.

**Speaker 2:** We can restructure this one. Um...

**Speaker 1:** Okay.

**Speaker 2:** We can add two more challenges then. Um, one is for the database re-iterations, uh, to—like this, uh, pre-batch and post-batch and all, one. And another is for, uh...

**Speaker 1:** Comparison.

**Speaker 2:** ...comparison, how we can bring it in. I think, yeah.

**Speaker 1:** Okay. What else? So did we face any issues in one-time data load?

**Speaker 2:** One-time data load, actually... I don't think in the one-time data load we didn't face any issue. One-time data... Delta run, data—first delta...

**Speaker 1:** Hey, um...

**Speaker 2:** Yeah.

**Speaker 1:** Go.

**Speaker 2:** Yeah. Should we mention anything about moving, uh, all the, uh, Scala jobs into a shell script as far as possible?

**Speaker 1:** No, no, no. No. So this is—see, they will be interested in whatever...

**Speaker 2:** I don't think first run we didn't face any issues.

**Speaker 1:** First time load had issues. We had to... Something happened.

**Speaker 2:** Uh, that was, um, uh, database, uh, we need to re—like, uh, we need to make some changes to the database structure, I believe. That...

**Speaker 1:** Oh, yeah.

**Speaker 2:** That didn't do any logical issues, actually.

**Speaker 1:** Correct, correct, correct, correct.

**Speaker 2:** That is the size of the account, um...

**Speaker 1:** One minute, huh?

**Speaker 2:** Uh, yeah, size of the pricing assets—asset values, right? It was exceeding the...

**Speaker 1:** ...10 power—I—I don't remember the exact number, but it was exceeding few of the accounts.

**Speaker 2:** Yeah.

**Speaker 1:** Hello, Karthik, give me a minute, okay?

**Speaker 2:** Yes, sure, sure.

**Speaker 1:** Hello?

**Speaker 2:** Uh, yeah, yeah, Sunil, I was on mute.

**Speaker 1:** Yeah, yeah, I'm back. I'm back. Hey, um, Ranjith is asking what happened with that, uh, the DBA stuff, right?

**Speaker 2:** Yeah, I was, uh, preparing a write-up for that. Um, she came back. This is the same issue which we had earlier. Um, what is it, um...

**Speaker 1:** Do you want—you want to have a story on that one or something, he is asking?

**Speaker 2:** Actually, the story is there already. I'm not sure, uh, Devon worked on it, uh, to look into an alternative to optimize the, uh, existing, uh, loading of data.

**Speaker 1:** Okay.

**Speaker 2:** I don't know what happened then. Uh, he was working for two sprints, I believe. Uh, he moved the story to the next sprint and worked on it. I'm not sure what happened because, um, only solution is we need to use `COPY`—load it into staging file—staging table and, uh, consume it. Because right now, what happens, each and every record, there are, um, two or, uh, minimum two, uh, connections were made for each and every record. So when it—when it happens in a month-end, the throughput will also, uh, get maximized. Yeah, the throughput also will hit the limit. Also, what happens, for each and every record update, uh, it will process it as a separate transaction and everything will happen end-to-end in the, uh, database. So the CPU also will hit the limit. That is what is happening right now.

**Speaker 1:** I got you. So the only way is to...

**Speaker 2:** Yeah, we need to move it away from one connection per record somehow. Yes, if we go to staging table, more than 80% of the, uh, time will get cut down, more than 80% of the resource usage will get cut down.

**Speaker 1:** Yeah.

**Speaker 2:** Because everything will happen internally.

**Speaker 1:** You have to put it from staging onto these regular tables, right?

**Speaker 2:** Yeah, from staging to regular tables, it is—there is no complicated, uh, process. It is just a copy—insert, only direct inserts are there. I saw the process, what is happening in the application, the web app.

**Speaker 1:** Okay, okay. So it won't take much time...

**Speaker 2:** No, now also...

**Speaker 1:** You get the file from mainframe...

**Speaker 2:** Yeah.

**Speaker 1:** Correct.

**Speaker 2:** Uh-huh.

**Speaker 1:** And then it's direct insert there?