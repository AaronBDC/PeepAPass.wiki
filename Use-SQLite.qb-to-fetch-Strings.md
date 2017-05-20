<h1>Snippets for using sqliteqb (query.db):</h1>
//    	strPwd= "x123456789a123456789b123456789c123456789d";		// 41 char pwd
//    	strUser= "1234567890123456789012345678901234567890@email.com";								// 40 char username
//    	strSite= "http://domain.web-site.com/accounts";						// 36 char website

    	/// @COMEBACK WHEN Batch is pulled from query.db
//		 createCardBatch(strSite, strUser, strPwd);


<h1>Different Cards are used in in MainActivity.java</h1>

<h2>Full Card </h2>
//	    /// card 2	-- full card as bg doesnt work because text w/ username is cut off after 35 characters
//	    bcard = new Card(this);
//    	bcard.setText("Username:\n" + sUser + "\nPassword:\n" + sPwd);		// forty char pwd									// text for password
//    	bcard.setFootnote(sSite);		// footer with username @ website
//    	bcard.setImageLayout(Card.ImageLayout.FULL);					// full layout
//    	bcard.addImage(R.drawable.website);							// image of website
//    	bCards.add(bcard);
//    	tm = TimelineManager.from(this);
//	    cardId = tm.insert(bcard);
<h2>More-Full Card</h2>
//	    /// card 3  -- works just like card one but cuts off site address in footnote
//	    bcard = new Card(this);
//    	bcard.setText("Username:\n" + sUser + "\nPassword:\n" + sPwd);		// forty char pwd									// text for password
//    	bcard.setFootnote(sSite);		// footer with username @ website
//    	bcard.setImageLayout(Card.ImageLayout.LEFT);					// full layout
//    	bcard.addImage(R.drawable.website);							// image of website
//    	bCards.add(bcard);
//    	tm = TimelineManager.from(this);
//	    cardId = tm.insert(bcard);
//    }    



=-=-=