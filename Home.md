This is a reference to code that I learn for ServiceNow

// deployment script example:
`(function(){
	/*
	*
	*    Here a general code documentation go, 
	*    IT is also much better if we spcifies what we need exsatly to run
	*
	*/

	var limit = 100;
	var execute = false;
	// used for dated
	var gdt = new GlideDateTime(incidentGr.sys_created_on).getByFormat("2022-01-17 10:49:51");
	// Find out which scope is running in


	if(!gs.getCurrentScopeName() == 'global') {
		gs.info('please run in the Global scope');
		return;
	}
    
	// Find all active records
	// (21-01-22 / AYO)
	var incidentGr = new GlideRecord('incident');
	incidentGr.addActiveQuery();
	incidentGr.setLimit(100);
	incidentGr.query();

	var message = '\n\nLimit is: {0}\nTotal Entries Will be operated on: {1}\nIMPORTANT NOTE: EXECUTE FLAG IS SET TO = {2}\n\n';
	var status ='\n\nWe Worked on: {0} Entries\n';
	var finalLog = '\n\nWe Worked on a total of: {0} entries Time: {1}';

	gs.info(message, limit, incidentGr.getRowCount(), execute);

	var count = 0;

	while(incidentGr.next()) {

		if (execute) {			
			gs.info('íncident:{0} CRETAED ON: {1}', [incidentGr.number, incidentGr.sys_created_on]);
		}

		if(execute == true && count % 15 == 0) {
			gs.info(status, count);
		}
		count++;
	}
	gs.info(finalLog, count, gs.info());

}());`

