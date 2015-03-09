####make Aclog instance

	Aclog aclog=new Aclog(new OauthEcho(new AclogOauthEchoCheck(),null));

####call api

	ArrayList<AclogStatus> list = aclog.tweets().userTimeline().screenName("meil_mitu").count(13).call();

####use OauthEcho
*set Keys and Tokens*  
*call authorization(true)*

	Aclog aclog = new Aclog(new OauthEcho(new AclogOauthEchoCheck(),null,"ConsumerKey","ConsumerSecret","AccessToken","AccessTokenSecret"));
	ArrayList<AclogStatus> list = aclog.tweets().userTimeline().authorization(true).screenName("meil_mitu").count(13).call();

####change host

	UserTimeline ut=aclog.tweets().userTimeline().authorization(true).screenName("ICS_sora_meil");
	ut.setHost("Host");