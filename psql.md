
Connect to isabel dev env via cli:

	psql -h dockervm-default.test.aca-it.be -w isanext isanext_user

Password is managed via ~/.pgpass:

dockervm-default.test.aca-it.be:5432:*:isanext_owner:isanext_owner
dockervm-default.test.aca-it.be:5432:*:isanext_user:isanext_user
