NOTES:
IF YOU HAVE ANY PROBLEM RECOVER YOUR LAST BACKUP WITH THIS heroku pg:backups restore  b007 DATABASE_URL -a murnow-production --confirm murnow-production
staging database


MIGRATION FROM PRODUCTION-> STAGING-> UPDATE-> LOCAL-> PRODUCTION


1. First phase
heroku pg:backups capture --app murnow-staging-app
heroku pg:copy  murnow-production::red  murnow-staging-app::maroon --confirm murnow-staging-app
heroku restart -a murnow-staging-app

2. Update staging with import-data-system
foreman start with staging database

3. Migrate data to production

	FIRST OPTION: staging -> local_murnow -> production (ONLY TABLE PRODUCTS)
	curl -o staging-backup.dump `heroku pg:backups public-url --app murnow-staging-app`
	pg_restore --verbose --clean --no-acl --no-owner -h localhost -U ekaitz -d local_murnow staging-backup.dump
	pg_dump -Fc --no-acl --data-only  --no-owner -h localhost -U ekaitz -t products local_murnow  > products_table.dump
	heroku pg:backups capture --app murnow-production
	pg_restore -d 'postgres://username:password@ec2-107-21-105-116.compute-1.amazonaws.com:5432/d3pprfouib09s' products_table.dump 
	heroku restart -a murnow-production

MIGRATION FROM LOCAL TO PRODUCTION  PRODUCTION-> STAGING-> LOCAL-> UPDATE-> PRODUCTION


1. First phase
heroku pg:backups capture --app murnow-staging-app
heroku pg:copy  murnow-production::red  murnow-staging-app::maroon --confirm murnow-staging-app
heroku restart -a murnow-staging-app

2. Update staging with import-data-system
curl -o latest.dump `heroku pg:backups public-url -a  murnow-staging-app`
pg_restore --verbose --clean --no-acl --no-owner -h localhost -U ekaitz  -d local_murnow latest.dump

3. Migrate data to production

	FIRST OPTION: local_murnow -> production (ONLY TABLE PRODUCTS)
	foreman start
	pg_dump -Fc --no-acl --data-only  --no-owner -h localhost -U ekaitz -t products local_murnow  > products_table.dump
	heroku pg:backups capture --app murnow-production
	pg_restore -d 'postgres://username:password@ec2-107-21-105-116.compute-1.amazonaws.com:5432/d3pprfouib09s' products_table.dump 
	heroku restart -a murnow-production









