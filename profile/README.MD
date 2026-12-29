# Mock GitHub Organization(s)


## GitHub Org Use Cases

### Transitional Project "Incubator"
The [MCTs at INCF organization](https://github.com/MATLAB-Community-Toolboxes-at-INCF) illustrates this use case for projects of one language. This could be extended/adapted to cover multiple languages unified by a domain or theme. 

### Multilingual Project
| Repository | About | 
| --- | --- | 
| Core Implementation | Project's core implementation, possibly with a reference language binding (e.g., a high-level language) maintained by core implementation developers | 
| Language Binding | Binding to core implementation with a distinct language (may be maintained by team distinct from core implementation) | 
| Shared Data | Maintenance of information/data different teams can build & test against independently | 

One project that's adopted this pattern is [Cantera](https://github.com/Cantera).

### Course
| Repository | About | Type |
| --- | --- | --- |
| Intro Module(s) | Short introductory module(s) suited to run on MATLAB Online & use MATLAB Drive. May contain public solution which students can check on honor system. | Public | 
| Course Module(s) | Additional module(s) for enrollees of the course | Public or Private (*) | 
| Teacher's Guide | Contains solutions intended only for TAs and other instructors adopting these course modules | Private |

<sub>(*) Even if public, content may not be broadly runnable, e.g., data sizes may exceed MATLAB Online or GitHub hard or practical limits, content may require student inputs/edits that are not publicly visible, or otherwise not designed for low-barrier broad reuse.</sub>
