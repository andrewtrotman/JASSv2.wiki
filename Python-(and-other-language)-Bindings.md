JASS uses [SWIG](http://www.swig.org) to generate bindings for languages other than C++.  This has been tested for Python as Python was the first language that a request came in for.

The build should create ```pyjass.py``` and ```_pyjass.so```.  Both of these files are needed for the Python interface.  Put both of these files in the appropriate place (which might be the "current" directory).  You can then start Python and import pyjamas thus:

```
Python3
import pyjass
```

Then the following API methods are available (with prototypes given in C++):

```
JASS_ERROR load_index(size_t index_version);
JASS_ERROR load_index(size_t index_version, bool verbose);
uint32_t get_document_count(void);
std::string get_encoding_scheme_name(void);
int32_t get_encoding_scheme_d(void);
JASS_ERROR load_oracle_scores(std::string filename);
JASS_ERROR set_postings_to_process_proportion(double percent);
JASS_ERROR set_postings_to_process(size_t count);
uint32_t get_postings_to_process(void);
uint32_t get_max_top_k(void);
JASS_ERROR set_top_k(size_t k);
uint32_t get_top_k(void);
JASS_ERROR set_accumulator_width(size_t width);
JASS_ERROR use_ascii_parser(void);
JASS_ERROR use_query_parser(void);
JASS_anytime_result search(const std::string &query);
```

