setup:
	bash setup.sh

reset:
	rm -rf logs/* data/processed/* && echo "Environment reset complete."

backup:
	mkdir -p data/backups && cp -r config data/backups/$(shell date +%Y%m%d%H%M%S) && echo "Backup complete."
