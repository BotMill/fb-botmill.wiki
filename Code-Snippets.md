Library of awesome code snippets to help you create the perfect response of your Facebook bot.


# Events
**<h3>Message Event</h3>**

	@FbBotMillController(eventType=FbBotMillEventType.MESSAGE, text="Hi",caseSensitive = true)
	    public void sendMessage() {
                reply(new MessageAutoReply("Hello World!"));
	}
	
**<h3>Pattern Event</h3>**

	@FbBotMillController(eventType = FbBotMillEventType.MESSAGE_PATTERN, pattern = "(?i:hi)|(?i:hello)|(?i:hey)|(?i:good day)|(?i:home)")
	public void replyWithQuickReply() {
	    reply(new AutoReply() {
	    @Override
	    public FbBotMillResponse createResponse(MessageEnvelope envelope) {
	        return ReplyFactory.addTextMessageOnly("Text message with quick replies")
                    .addQuickReply("Quick reply 1", "Payload for quick reply 1").build(envelope);
	    }
	});

**<h3>Quick Reply Event</h3>**

	@FbBotMillController(eventType=FbBotMillEventType.QUICK_REPLY_MESSAGE, quickReplyPayload="useful_yes")
	public void sendMessage() {
	    reply(new MessageAutoReply("Hello World!"));
	}

**<h3>Location Event</h3>**

	@FbBotMillController(eventType=FbBotMillEventType.LOCATION)
	public void sendMessage() {
	    reply(new AutoReply() {
        @Override
        public FbBotMillResponse createResponse(MessageEnvelope envelope) {
            Location loc = new Location(); // custom Location object
            loc.setLatitude(((QuickReplyLocationPayload)envelope.getMessage().getAttachments().get(0).getPayload()).getCoordinates().getLatitude());
            loc.setLongitude(((QuickReplyLocationPayload)envelope.getMessage().getAttachments().get(0).getPayload()).getCoordinates().getLongitude());		
            return ReplyFactory.addTextMessageOnly("Your Location " + loc.getLatitude() + " and " + loc.getLongitude()).build(envelope);
        }
    });

**<h3>AnyEvent</h3>**

	@FbBotMillController(eventType=FbBotMillEventType.ANY)
	public void sendMessage() {
	    reply(new MessageAutoReply("Hello World!"));
	}
	
# Template
    
**<h3>Button Template</h3>**

	@FbBotMillController(eventType=FbBotMillEventType.MESSAGE, text="Hi",caseSensitive = true)
	public void sendMessage() {
	    reply(new AutoReply() {
			@Override
			public FbBotMillResponse createResponse(MessageEnvelope envelope) {
			    return ReplyFactory.addButtonTemplate("Test button template")
						.addPostbackButton("postback button", "postback button payload")
						.addPhoneNumberButton("phone number button", "+393541247844")
						.addUrlButton("web url button", "https://github.com/BotMill/fb-botmill").build(envelope);
			}
	    });
	}
	
**<h3>List Template</h3>**

	@FbBotMillController(eventType=FbBotMillEventType.MESSAGE, text="list template")
	public void sendMessage() {
	    reply(new AutoReply() {
			@Override
			public FbBotMillResponse createResponse(MessageEnvelope envelope) {
				return ReplyFactory.addListTemplate()
							.addElement("Classic T-Shirt Collection").setSubtitle("See all our colors")
											.addButton(ButtonFactory.createUrlButton("View",
													"https://peterssendreceiveapp.ngrok.io/collection"))
											.setImageUrl("https://peterssendreceiveapp.ngrok.io/img/collection.png")
											.setDefaultAction(ButtonFactory.createDefaultActionButton(
													"https://peterssendreceiveapp.ngrok.io/shop_collection"))
													.endElement()
							.addElement("Classic White T-Shirt")
									.setSubtitle("100% Cotton, 200% Comfortable")
									.addButton(ButtonFactory.createUrlButton("Shop Now",
											"https://peterssendreceiveapp.ngrok.io/shop?item=100"))
									.setImageUrl("https://peterssendreceiveapp.ngrok.io/img/white-t-shirt.png")
									.setDefaultAction(ButtonFactory.createDefaultActionButton(
											"https://peterssendreceiveapp.ngrok.io/view?item=100")).endElement()
							.addElement("Classic Blue T-Shirt")
									.setSubtitle("100% Cotton, 200% Comfortable")
									.addButton(ButtonFactory.createUrlButton("Shop Now",
											"https://peterssendreceiveapp.ngrok.io/shop?item=101"))
									.setImageUrl("https://peterssendreceiveapp.ngrok.io/img/blue-t-shirt.png")
									.setDefaultAction(ButtonFactory.createDefaultActionButton(
											"https://peterssendreceiveapp.ngrok.io/view?item=101")).endElement()
							.addElement("Classic Black T-Shirt")
									.setSubtitle("100% Cotton, 200% Comfortable")
									.addButton(ButtonFactory.createUrlButton("Shop Now",
											"https://peterssendreceiveapp.ngrok.io/shop?item=102"))
									.setImageUrl("https://peterssendreceiveapp.ngrok.io/img/black-t-shirt.png")
									.setDefaultAction(ButtonFactory.createDefaultActionButton(
											"https://peterssendreceiveapp.ngrok.io/view?item=102")).endElement()
							.addButton(ButtonFactory.createPostbackButton("View more", "view")).build(envelope);
			}
		});
	}
		
**<h3>Generic Template</h3>**

	@FbBotMillController(eventType=FbBotMillEventType.MESSAGE, text="generic template")
		public void sendMessage() {
		    reply(new AutoReply() {
				@Override
				public FbBotMillResponse createResponse(MessageEnvelope envelope) {
					return ReplyFactory.addGenericTemplate().addElement("Generic Template Element 1")
						.addPostbackButton("postback button", "postback button payload")
						.addPhoneNumberButton("phone number button", "+393541247844")
						.addUrlButton("web url button", "https://alvinjayreyes.com")
						.setSubtitle("Subtitle of element 1").setRedirectUrl("www.alvinjayreyes.com").endElement()
						.addQuickReply("Quick Reply 1", "Payload of Quick Reply 1").build(envelope);
				}
		});
	}
		
**<h3>Airline Boarding Pass Template</h3>**

	@FbBotMillController(eventType=FbBotMillEventType.MESSAGE, text="airline boarding pass template")
		public void sendMessage() {
		    reply(new AutoReply() {
				@Override
				public FbBotMillResponse createResponse(MessageEnvelope envelope) {
					return ReplyFactory.addAirlineBoardingPassTemplate("TEST TEMPLATE", "en_US")
										.setThemeColor("#009023")
										.addBoardingPass("Passenger 1", "13",
												"http://seeklogo.com/images/A/Airport-logo-912173495E-seeklogo.com.gif",
												"http://seeklogo.com/images/A/Airport-logo-912173495E-seeklogo.com.gif")
										.addFlightInfo("19099922").setArrivalAirport("SR", "Siracusa")
										.setDepartureAirport("CT", "Catania")
										.setFlightSchedule(Calendar.getInstance(), Calendar.getInstance()).endFlightInfo()
										.addAuxiliaryField("LABEL1", "VALUE1").addAuxiliaryField("LABEL2", "VALUE2")
										.addSecondaryField("SEC1", "SEC2")
										.setBarcodeImageUrl("http://www.qrstuff.com/images/sample.png")
										.setHeaderImageUrl("http://seeklogo.com/images/A/Airport-logo-912173495E-seeklogo.com.gif")
										.setHeaderTextField("HEADER TEXT").setQrCode("12345").setSeat("12")
										.setTravelClass(TravelClass.FIRST_CLASS).endBoardingPass()
										.addBoardingPass("Passenger 2", "213",
												"http://seeklogo.com/images/A/Airport-logo-912173495E-seeklogo.com.gif",
												"http://seeklogo.com/images/A/Airport-logo-912173495E-seeklogo.com.gif")
										.addFlightInfo("19099922").setArrivalAirport("SR", "Siracusa")
										.setDepartureAirport("CT", "Catania")
										.setFlightSchedule(Calendar.getInstance(), Calendar.getInstance()).endFlightInfo()
										.endBoardingPass().build(envelope);
				}
		});
	}
		
**<h3>Airline Checkin Template</h3>**

	@FbBotMillController(eventType=FbBotMillEventType.MESSAGE, text="airline checkin template")
		public void sendMessage() {
		    reply(new AutoReply() {
				@Override
				public FbBotMillResponse createResponse(MessageEnvelope envelope) {
					return ReplyFactory
							.addAirlineCheckinTemplate("Here's your checkin info", "en_US", "assaf", "www.aurasphere.co")
							.addFlightInfo("1234").setArrivalAirport("SR", "SR").setDepartureAirport("BG", "BG")
							.setFlightSchedule(Calendar.getInstance(), Calendar.getInstance()).endFlightInfo()
							.build(envelope);
				}
		});
	}
		
**<h3>Airline Itinerary Template</h3>**

	@FbBotMillController(eventType=FbBotMillEventType.MESSAGE, text="airline itinerary template")
		public void sendMessage() {
		    reply(new AutoReply() {
				@Override
				public FbBotMillResponse createResponse(MessageEnvelope envelope) {
					return ReplyFactory
							.addAirlineItineraryTemplate("Here's your itinerary", "en_US", "D0FQTK",
									new BigDecimal(4032.54), "USD")
							.setBasePrice(new BigDecimal(200.71)).addPassengerInfo("1", "Sarah Hum")
							.addPassengerInfo("2", "Jeremy Goldberg").addFlightInfo("123", "123", "1", TravelClass.BUSINESS)
							.setAircraftType("Boeing").setArrivalAirport("BG", "Bergamo")
							.setDepartureAirport("CT", "Catania")
							.setFlightSchedule(Calendar.getInstance(), Calendar.getInstance()).endFlightInfo()
							.addPassengerSegmentInfo("1", "2", "14A", "Economy").addProductInfo("Cabin", "Coach")
							.endPassengerSegmentInfo().addPriceInfo("Cabin", new BigDecimal(100))
							.addPriceInfo("Ticket", new BigDecimal(200)).setTax(new BigDecimal(200))
							.addQuickReply("OK", "OK").build(envelope);
				}
		});
	}
		
**<h3>Airline Flight Update Template</h3>**

	@FbBotMillController(eventType=FbBotMillEventType.MESSAGE, text="airline flight update template")
		public void sendMessage() {
		    reply(new AutoReply() {
				@Override
				public FbBotMillResponse createResponse(MessageEnvelope envelope) {
					return ReplyFactory
							.addAirlineFlightUpdateTemplate("Your flight has an update", "en_US", "121212",
									UpdateType.CANCELLATION)
							.addFlightInfo("120").setArrivalAirport("U2", "Bergamo").setDepartureAirport("D12", "Catania")
							.setFlightSchedule(Calendar.getInstance(), Calendar.getInstance()).endFlightInfo()
							.build(envelope);
				}
		});
	}

# Buttons

Buttons can be added to different templates. The framework has a class that represents a factory of different kinds of buttons that's available on the facebook messenger platform.  

    ReplyFactory.addButtonTemplate("This is a URL button")
                .addButton(ButtonFactory.createUrlButton("I'm a URL button", "http://www.technowebhub.com"))
                .addButton(ButtonFactory.createPostbackButton("Next up : PostBack", "botpostb_demo"))
                .build(envelope);

**<h3>URL Button</h3>**

    ButtonFactory.createUrlButton("I'm a URL button", "http://www.technowebhub.com")

**<h3>Postback Button</h3>**

    ButtonFactory.createPostbackButton("Next up : Url Button", "boturl_demo")

**<h3>Call Button</h3>**

    .addPhoneNumberButton("phone number button", "+393541247844")

**<h3>Share Button</h3>**

    .addShareButton()

**<h3>Buy Button</h3>**

    ButtonFactory.createBuyButton(ButtonType type, String payload, PaymentSummary paymentSummary);
	
	// or
	
	ReplyFactory.addGenericTemplate()
				.addElement("A simple Button Template with a Buy Button")
				.addButton(ButtonFactory.createBuyButton("buy_button_payload")
						.setPaymentSummary("USD",PaymentType.FIXED_AMOUNT,"BotMill.io")
						.addPriceLabel("A price label", "2")
						.setTestPayment(true)
						.addRequestedUserInfo(RequestedUserInfo.CONTACT_PHONE)
						.build()).endElement().
				build(envelope);
				
**<h3>Log In Button</h3>**

    ButtonFactory.createLoginButton(String url);

**<h3>Log Out Button</h3>**

    ButtonFactory.createLogoutButton();

# Quick Reply
**<h3>Replies</h3>**

    addActionFrame(new PostbackPatternEvent("search_menu"), new AutoReply() {
        @Override
        public FbBotMillResponse createResponse(MessageEnvelope envelope) {
            return ReplyFactory.addTextMessageOnly("Choose one").addQuickReply("Search", "keysearch").addQuickReply("Categories", "loadcateg").build(envelope);
        }
    });

**<h3>Location</h3>**

    addActionFrame(new PostbackPatternEvent("search_menu"), new AutoReply() {
        @Override
        public FbBotMillResponse createResponse(MessageEnvelope envelope) {
            return ReplyFactory.addTextMessageOnly("Share your location:").addQuickLocationReply("Send location").build(envelope);
        }
    });

# Sender Action

	//	TypingAction.TYPING_ON OR TYPING_OFF, OR MARK_SEEN
	addActionFrame(new MessagePatternEvent(Pattern.compile("(?i:hi)|(?i:hello)|(?i:hey)|(?i:good day)|(?i:home)")),
		new AutoReply() {
			@Override
			public FbBotMillResponse createResponse(MessageEnvelope envelope) {
				return ReplyFactory.addTypingAction(TypingAction.TYPING_ON).build(envelope);
			}
		}
	});
		
# Content Type
**<h3>Text Message</h3>**

    ReplyFactory.addTextMessageOnly("textmessage").build(envelope);    

**<h3>Audio Attachment</h3>**

    ReplyFactory.addAudioAttachment("audiourl").build(envelope);

**<h3>File Attachment</h3>**

    ReplyFactory.addFileAttachment("fileurl").build(envelope);


**<h3>Image Attachment</h3>**

    ReplyFactory.addImageAttachment("imageurl").build(envelope);

**<h3>Video Attachment</h3>**

    ReplyFactory.addVideoAttachment("videourl").build(envelope);

# Web View
# Thread Settings
**<h3>Account Linking Url</h3>**

    addActionFrame(new PostbackEvent("start"), new AutoReply() {
        @Override
        public FBotResponse createResponse(MessageEnvelope envelope) {
            return ReplyFactory.addGenericTemplate().addElement("Logon to BBank")
                    .setImage("http://www.free-icons-download.net/images/bank-logo-icon-70261.png")
                    .addLoginButton("https://www.technowebhub.com/login.php")
                    .endElement().build(envelope);
        }
    });


**<h3>Domain Whitelisting</h3>**

    List<String> whitelist = new ArrayList<String>();
    whitelist.add("https://www.technowebhub.com/");
    FbBotMillThreadSettingsConfiguration.setWhiteListDomains(whitelist);

    OR

    FBotThreadSettingsConfiguration.addWhiteListDomain("https://www.technowebhub.com/login.php");

**<h3>Get Started Button</h3>**

    FBotThreadSettingsConfiguration.setGetStartedButton("Hello");

**<h3>Greeting Text</h3>**

    FBotThreadSettingsConfiguration.setGreetingMessage("Just little me giving you your daily dose of Knowledge!");

**<h3>Payment Settings</h3>**

    List<String> testers = new ArrayList<String>();
    testers.add(mockId);
    PaymentSettings settings = new PaymentSettings();
    settings.setPaymentTesters(testers);
    settings.setPaymentDevModeAction(PaymentDevModeAction.ADD);
    settings.setPublicKey("-----BEGIN PGP PUBLIC KEY BLOCK-----***\n-----END PGP PUBLIC KEY BLOCK-----\n");
    FbBotMillThreadSettingsConfiguration.addPaymentSettings(settings);

**<h3>Persistent Menu</h3>**

    List<Button> buttons = new ArrayList<Button>();
    buttons.add(ButtonFactory.createPostbackButton("Random Trivia", "randomtriv"));
    buttons.add(ButtonFactory.createPostbackButton("My Score", "my_score"));
    buttons.add(ButtonFactory.createPostbackButton("Trivia Quiz!", "quiz_start"));
    FBotThreadSettingsConfiguration.setPersistentMenu(buttons);

# User Profile Retrieval

    addActionFrame(new MessageEvent("getprofile"), new AutoReply() {
        @Override
        public FBotResponse createResponse(MessageEnvelope envelope) {
            FacebookUserProfile userProfile = getUserProfile(envelope.getSender().getId());
            return ReplyFactory.addTextMessageOnly("Hi " + userProfile.getFirstName()).build(envelope);
        }
    });
