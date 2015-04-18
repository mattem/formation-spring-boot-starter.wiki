[![Build Status](https://travis-ci.org/mattem/formation-spring-boot-starter.svg?branch=master)](https://travis-ci.org/mattem/formation-spring-boot-starter)

#### What is Formation?
Formation is a Spring Boot starter that helps build dynamic forms for your web front end. It will find and analyse your projects Pojo, or any object you point it to, and provide a form description that can be passed to Formations front end processing. 

#### Sounds good, but I bet I have to annotate everything...
No, not necessarily. Formation tries to make good assumptions about how to generate your form, based on what it's found in the Pojo, however, for finer grained control there are annotations that can be added at class and method level. 


#### Todo
Items that require work, in both spring-boot-starter-formation and ngFormation
- [x] ~~ngFormation / Formation: Support for 'Object'~~
- [ ] ngFormation / Formation: Refine Object support (allow extends)
- [ ] ngFormation: Populate form from object
- [ ] ngFormation: Tidy up labels of form 
- [ ] ngFormation / Formation: Custom labels
- [ ] Formation: Supporting more field customisers. 
- [ ] ngFormation / Formation: Autocomplete inputs (customising field)  
- [ ] ngFormation / Formation: Validation