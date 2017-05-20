Welcome to the PeepAPass wiki!


<h1>snippets for using sqliteqb (query.db):</h1>
//    	strPwd= "x123456789a123456789b123456789c123456789d";		// 41 char pwd
//    	strUser= "1234567890123456789012345678901234567890@email.com";								// 40 char username
//    	strSite= "http://domain.web-site.com/accounts";						// 36 char website

    	/// @COMEBACK WHEN Batch is pulled from query.db
//		 createCardBatch(strSite, strUser, strPwd);


<h1>Different Cards in MainActivity.java</h1>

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


<h1>Make a card with Spoken Text </h1>

<h2>Do something with SpokenText</h2>
//    @Override
//	protected void onResume() {
//    	ArrayList<String> voiceResults = getIntent().getExtras().getStringArrayList(RecognizerIntent.EXTRA_RESULTS);
//    	String spokenText = voiceResults.get(0);
//    	// do something with spokenText.
//
//    	
//    	//make a card with spoken text
////        mCards = new ArrayList<Card>();
//
//        Card card;        
//    	
//    	card = new Card(this);
//        card.setText(spokenText);
//        card.setFootnote(spokenText);
////        card.setImageLayout(Card.ImageLayout.FULL);
////        card.addImage(R.drawable.google);
////        card.addImage(R.drawable.netflix);
////        card.addImage(R.drawable.theunder);
//        mCards.add(card);      	
//    	
//    	
//    	
//    	
//		super.onResume();
//	}



=-=-=
<h1>Extra Cards</h1>
<h2>Repeatable for MainActivity.java</h2>

	  /// simplest card
        card = new Card(this);
        card.setText("Password");		// forty char pwd									// text for password
        card.setFootnote("User (@Site) ");		// footer with username @ website
        mCards.add(card);
	    
	    
	    
	    
	    
// beginning of LEFT LAYOUT
        card = new Card(this);
        card.setText("Password @ http://www.website.com");									// text for password
        card.setFootnote("Username");		// footer with username @ website
        card.setImageLayout(Card.ImageLayout.LEFT);					// full layout
        card.addImage(R.drawable.website);							// image of website
        mCards.add(card);

       
        card = new Card(this);
        card.setText("ftp://ftp.the-under.net - Password: FAKEPw!!123");				// text for password
        card.setFootnote("Username: ion");		// footer with ssid
        card.setImageLayout(Card.ImageLayout.LEFT);
        card.addImage(R.drawable.theunder);
        mCards.add(card);

        
        /// cafe press
        card = new Card(this);
        card.setText("https://members.cafepress.com - Password: FAKEPw!!123");				// text for password
        card.setFootnote("Username: auser@yahoo.com");		// footer with ssid
        card.setImageLayout(Card.ImageLayout.LEFT);
        card.addImage(R.drawable.cafepress);
        mCards.add(card);

        
        //// google
        card = new Card(this);
        card.setText("URL: https://accounts.google.com  - Password: 2day@2oCLOCK");				// text for password
        card.setFootnote("Username: auser@gmail.com");		// footer with ssid
        card.setImageLayout(Card.ImageLayout.LEFT);
        card.addImage(R.drawable.googlelogo2);
        mCards.add(card);

        
        /// fandango
        card = new Card(this);
        card.setText("Password: FAKEPw!!123");				// text for password
        card.setFootnote("Username: auser@gmail.com @ https://tickets.fandango.com");		// footer with ssid
        card.setImageLayout(Card.ImageLayout.LEFT);
        card.addImage(R.drawable.fandango);
        mCards.add(card);

        
        
        /// netflix
        card = new Card(this);
        card.setText("Password: kitkat123");				// text for password
        card.setFootnote("Username: auser@gmail.com @ https://www.netflix.com");		// footer with ssid
        card.setImageLayout(Card.ImageLayout.LEFT);
        card.addImage(R.drawable.netflix);
        mCards.add(card);

        /// hulu
        card = new Card(this);
        card.setText("Password: kitkat123");				// text for password
        card.setFootnote("Username: auser@gmail.com @ https://www.hulu.com");		// footer with ssid
        card.setImageLayout(Card.ImageLayout.LEFT);
        card.addImage(R.drawable.huluplus);
        mCards.add(card);

        
        ///netvibes
        card = new Card(this);
        card.setText("Password: password123");				// text for password
        card.setFootnote("Username: auser@gmail.com @ http://www.netvibes.com");		// footer with ssid
        card.setImageLayout(Card.ImageLayout.LEFT);
        card.addImage(R.drawable.netvibes);
        mCards.add(card);

        
        ///homewifi
        card = new Card(this);
        card.setText("2day@10oclock");				// text for password
        card.setFootnote("WPA @ SSID: autokrator");		// footer with ssid
        card.setImageLayout(Card.ImageLayout.LEFT);
        card.addImage(R.drawable.verizon);
        mCards.add(card);

        
        
        /// netgear
        card = new Card(this);
        card.setText("password123PASSWORD!@#");				// text for password
        card.setFootnote("WPA @ SSID: undernet king");		// footer with ssid
        card.setImageLayout(Card.ImageLayout.LEFT);
        card.addImage(R.drawable.netgear);
        mCards.add(card);        
        
        // verizon
        card = new Card(this);
        card.setText("FAKEPw!!123");				// text for password
        card.setFootnote("admin @ http://192.168.1.1");		// footer with ssid
        card.setImageLayout(Card.ImageLayout.LEFT);
        card.addImage(R.drawable.verizon);
        mCards.add(card);
        
        //// sprint
        card = new Card(this);
        card.setText("password123");				// text for password
        card.setFootnote("auser @ https://shop.sprint.com");		// footer with ssid
        card.setImageLayout(Card.ImageLayout.LEFT);
        card.addImage(R.drawable.sprint);
        mCards.add(card);
// end of LEFT layout       
	    
	    
	    
        ////fulllll
//        card = new Card(this);
//        card.setText("Username @ www.website.com");									// text for password
//        card.setFootnote("Password");		// footer with username @ website
//        card.setImageLayout(Card.ImageLayout.FULL);					// full layout
//        card.addImage(R.drawable.website);							// image of website
//        mCards.add(card);       
        
        ///	the under
        card = new Card(this);
        card.setText("netrider @ www.the-under.net");									// text for password
        card.setFootnote("password123PASSWORD!@#FAKEPw!!123@#FAKEPw!!123");		// footer with ssid
        card.setImageLayout(Card.ImageLayout.FULL);	
        card.addImage(R.drawable.theunder);								
        mCards.add(card);
       
        ///	the under
        card = new Card(this);
        card.setText("password123PASSWORD!@#FAKEPw!!123@#FAKEPw!!123");									// text for password
        card.setFootnote("netrider @ www.the-under.net");		// footer with ssid
        card.setImageLayout(Card.ImageLayout.FULL);	
        card.addImage(R.drawable.theunder);								
        mCards.add(card);

        ///	the under
        card = new Card(this);
        card.setText("password123PASSWORD!@#FAKEPw!!123@#FAKEPw!!123");									// text for password
        card.setFootnote("netrider @ www.the-under.net");		// footer with ssid
//        card.setImageLayout(Card.ImageLayout.FULL);	
//        card.addImage(R.drawable.theunder);								
        mCards.add(card);        
        
        card = new Card(this);
        card.setText("ftp://ftp.the-under.net - Password: FAKEPw!!123");				// text for password
        card.setFootnote("Username: ion");		// footer with ssid
        card.setImageLayout(Card.ImageLayout.FULL);
        card.addImage(R.drawable.theunder);
        mCards.add(card);

        
        /// cafe press
        card = new Card(this);
        card.setText("https://members.cafepress.com \n Password: FAKEPw!!123");				// text for password
        card.setFootnote("Username: auser@yahoo.com");		// footer with ssid
        card.setImageLayout(Card.ImageLayout.FULL);
        card.addImage(R.drawable.cafepresslogo);
        mCards.add(card);

        
        //// google
        card = new Card(this);
        card.setText("URL: https://accounts.google.com  - Password: 2day@2oCLOCK");				// text for password
        card.setFootnote("Username: auser@gmail.com");		// footer with ssid
        card.setImageLayout(Card.ImageLayout.FULL);
        card.addImage(R.drawable.googlelogo2);
        mCards.add(card);

        
        /// fandango
        card = new Card(this);
        card.setText("Password: FAKEPw!!123");				// text for password
        card.setFootnote("Username: auser@gmail.com @ https://tickets.fandango.com");		// footer with ssid
        card.setImageLayout(Card.ImageLayout.FULL);
        card.addImage(R.drawable.fandango2);
        mCards.add(card);

        
        
        /// netflix
        card = new Card(this);
        card.setText("Password: kitkat123");				// text for password
        card.setFootnote("Username: auser@gmail.com @ https://www.netflix.com");		// footer with ssid
        card.setImageLayout(Card.ImageLayout.FULL);
        card.addImage(R.drawable.netflix);
        mCards.add(card);

        /// hulu
        card = new Card(this);
        card.setText("Password: kitkat123");				// text for password
        card.setFootnote("Username: auser@gmail.com @ https://www.hulu.com");		// footer with ssid
        card.setImageLayout(Card.ImageLayout.FULL);
        card.addImage(R.drawable.hulu);
        mCards.add(card);

        
        ///netvibes
        card = new Card(this);
        card.setText("Password: password123");				// text for password
        card.setFootnote("Username: auser@gmail.com @ http://www.netvibes.com");		// footer with ssid
        card.setImageLayout(Card.ImageLayout.FULL);
        card.addImage(R.drawable.netvibes);
        mCards.add(card);

        
        ///homewifi
        card = new Card(this);
        card.setText("2day@10oclock");				// text for password
        card.setFootnote("WPA @ SSID: autokrator");		// footer with ssid
        card.setImageLayout(Card.ImageLayout.FULL);
        card.addImage(R.drawable.verizonfios);
        mCards.add(card);

        
        
        /// netgear
        card = new Card(this);
        card.setText("password123PASSWORD!@#");				// text for password
        card.setFootnote("WPA @ SSID: undernet king");		// footer with ssid
        card.setImageLayout(Card.ImageLayout.FULL);
        card.addImage(R.drawable.netgear);
        mCards.add(card);        
        
        // verizon
        card = new Card(this);
        card.setText("FAKEPw!!123");				// text for password
        card.setFootnote("admin @ http://192.168.1.1");		// footer with ssid
        card.setImageLayout(Card.ImageLayout.FULL);
        card.addImage(R.drawable.verizonfios);
        mCards.add(card);
        
        //// sprint
        card = new Card(this);
        card.setText("password123");				// text for password
        card.setFootnote("auser @ https://shop.sprint.com");		// footer with ssid
        card.setImageLayout(Card.ImageLayout.FULL);
        card.addImage(R.drawable.sprint);
        mCards.add(card);
///// end of FULL layout        
	    
	    
	    
	    
	    
	    
	    
//// cards using same username and password in two different layouts LEFT and FULL
        
        //// LEFT
        card = new Card(this);
        card.setText("auser@gmail.com");
        card.setFootnote("2day@2oCLOCK");
        card.setImageLayout(Card.ImageLayout.LEFT);
        card.addImage(R.drawable.google);
        card.addImage(R.drawable.netflix);
        card.addImage(R.drawable.theunder);
        mCards.add(card);
	    cardId = tm.insert(card);
        /// FULL
        card = new Card(this);
        card.setText("auser@gmail.com");
        card.setFootnote("2day@2oCLOCK");
        card.setImageLayout(Card.ImageLayout.FULL);
        card.addImage(R.drawable.google);
        card.addImage(R.drawable.netflix);
        card.addImage(R.drawable.theunder);
        mCards.add(card); 	    
	    cardId = tm.insert(card);
    
    