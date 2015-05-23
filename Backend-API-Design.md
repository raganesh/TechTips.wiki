Good principles discussed at [Vinay Sahni's Blog](http://www.vinaysahni.com/best-practices-for-a-pragmatic-restful-api).

There is an excellent series in [Apigee Blog](https://blog.apigee.com/detail/api_design_are_you_a_rest-afarian_or_a_rest_pragmatist/) about ReSTful API Design:

1. [nouns are good, verbs are bad](https://blog.apigee.com/detail/restful_api_design_nouns_are_good_verbs_are_bad/)
1. [plural nouns and concrete names](https://blog.apigee.com/detail/restful_api_design_plural_nouns_and_concrete_names/)
1. [simplify associations, sweep complexities under the HTTP?](https://blog.apigee.com/detail/simplify_associations_sweep_complexities_under_the_http/)
1. [what about errors?](https://blog.apigee.com/detail/restful_api_design_what_about_errors/)
1. [tips for versioning](https://blog.apigee.com/detail/restful_api_design_tips_for_versioning/)
1. [can your API give developers just the information they need?](https://blog.apigee.com/detail/restful_api_design_can_your_api_give_developers_just_the_information/)
1. [support multiple formats](https://blog.apigee.com/detail/restful_api_design_support_multiple_formats/)
1. [what about attribute names?](https://blog.apigee.com/detail/restful_api_design_what_about_attribute_names/)
1. [what about responses that don't involve resources?](https://blog.apigee.com/detail/restful_api_design_what_about_responses_that_dont_involve_resources)
1. [tips for search](https://blog.apigee.com/detail/restful_api_design_tips_for_search/)
1. [what about counts?](https://blog.apigee.com/detail/restful_api_design_what_about_counts/)
1. [consolidate API requests in one subdomain](https://blog.apigee.com/detail/restful_api_design_consolidate_api_requests_in_one_subdomain/)
1. [tips for handling exceptional behavior](https://blog.apigee.com/detail/restful_api_design_tips_for_handling_exceptional_behavior/)
1. [authentication](https://blog.apigee.com/detail/restful_api_design_authentication)
1. [how many versions?](https://blog.apigee.com/detail/restful_api_design_how_many_versions)
1. [making requests](https://blog.apigee.com/detail/restful_api_design_making_requests/)
1. [chatty APIs](https://blog.apigee.com/detail/restful_api_design_chatty_apis/)
1. [complement with an SDK](https://blog.apigee.com/detail/restful_api_design_complement_with_sdk/)
1. [API Virtualization](https://blog.apigee.com/detail/restful_api_design_api_virtualization/)

Taking a leaf out of Google GData API, the following [HTTP response codes](http://en.wikipedia.org/wiki/List_of_HTTP_status_codes) will be used: 200, 201, 304, 400, 401, 403, 404, 409, 410 & 500. Maybe even avoid 409 & 410 (just use 400 instead).