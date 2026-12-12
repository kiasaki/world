run:
	python3 -m http.server

deploy:
	rsync -rv --del --exclude .git/ --exclude makefile --rsync-path="sudo rsync" . hq:/var/www/www.atriumph.com/
