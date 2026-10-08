# Builds the Internet-Draft version of the LiTS specification
#
# Requires Ruby with Bundler and Python 3. The tools (kramdown-rfc and xml2rfc) are installed
# into the build directory on first use, with the versions from Gemfile.lock and
# requirements.txt.
#
#   make          text and HTML version
#   make clean    remove the generated files (but keep the installed tools)

DRAFT := draft-jaeger-lits
BUILD := $(abspath ../build/draft)
VENV := $(BUILD)/venv
GEMS := $(BUILD)/gems

# install the gems into the build directory instead of system-wide (similar to a venv)
export BUNDLE_GEMFILE := $(CURDIR)/Gemfile
export BUNDLE_PATH := $(GEMS)
# cache of the references fetched by kramdown-rfc
export KRAMDOWN_REFCACHEDIR := $(BUILD)/refcache

KRAMDOWN := bundle exec kramdown-rfc
XML2RFC := $(VENV)/bin/xml2rfc

.PHONY: all xml txt html clean

all: txt html

xml: $(BUILD)/$(DRAFT).xml
txt: $(BUILD)/$(DRAFT).txt
html: $(BUILD)/$(DRAFT).html

$(BUILD)/$(DRAFT).xml: $(DRAFT).md $(GEMS)/.installed
	$(KRAMDOWN) $< > $@.tmp
	mv $@.tmp $@

$(BUILD)/$(DRAFT).txt: $(BUILD)/$(DRAFT).xml $(VENV)/.installed
	$(XML2RFC) --text --out $@ $<

$(BUILD)/$(DRAFT).html: $(BUILD)/$(DRAFT).xml $(VENV)/.installed
	$(XML2RFC) --html --out $@ $<

$(GEMS)/.installed: Gemfile $(wildcard Gemfile.lock)
	mkdir -p $(BUILD)
	bundle install
	touch $@

$(VENV)/.installed: requirements.txt
	python3 -m venv $(VENV)
	$(VENV)/bin/pip install --quiet -r requirements.txt
	touch $@

clean:
	rm -f $(BUILD)/$(DRAFT).xml $(BUILD)/$(DRAFT).txt $(BUILD)/$(DRAFT).html
