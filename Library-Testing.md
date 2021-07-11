# 1  Quality
When we think about QUALITY, some of the below are facts about it which comes into our mind:
* Engineering meets Perfection
* Business records Success
* Shake-hands inspires Confidence
* Outside as well as Inside
* By itself, is a Signature ![SignatureImage](https://github.com/cnkarian/LetsLearn/blob/main/signature.png)

# 2  Software Testing
The key aspects about software testing, which leads us to quality are
* It focuses on identifying & simulating end user & end user scenarios
* Results in finding bugs or defects
* Ensures Superior Quality
* While doing testing, it has to be with Reliability | Speed | Repeatability
* Testing could of different types based on how it is conducted, broadly classified as [Black | White | Gray] box Testing
* It also could be different by what is tested, broadly classified as Functional | Non-Functional

# 3  Software Testing Process
The key phases of the software testing process in described below:
![SoftwareTestingProcess](https://github.com/cnkarian/LetsLearn/blob/main/SotwareTestingProcess.png)

# 4  Library Quality
* High quality libraries helps thousands of softwares or apps to run well around the globe
* It may also helps to create more libraries itself, which in-turn results in even more happy softwares
* Good quality libraries make software development easier, faster & smarter !

# 5  Library Testing – Test Analysis & Plan
At very basic, we need to 
* Reserve a duration to test the library at the end of complete development.
* Similarly a time duration be planned for retesting after any issue found is fixed
## 5.1  General Test Aspects
* Documentation | Usability | Compliance
* Functionality
* Non-Functional

### 5.1.1  Documentation: Usability & Compliance <img align="right" width="300" height="250" src="https://github.com/cnkarian/LetsLearn/blob/main/ReadmeCompliance.png">
After we have developed a library successfully, when we want to contribute it to the opensource, one of the main factor which decides the adoption rate of the library by others is its documentation. Yes, the documentation about the features of our library, its usage patterns etc are the very important for any developer to consume your library successfully.

Similarly, it is very important to let others know under what licensing are we publishing the library so that, others can take an informed decision while they consider our library for usage in their app or project.

These are often Neglected ! Yet, the most important for true success!!!

### 5.1.2  Functionality 

Once the basic usability and compliance aspects of a library is assured, the next most important thing is ensure that the functionality itself is working. When we want to ensure functionality we would need to ensure it for at least the below:
* List of exposed APIs
* Method signatures – Optimized | Comparable
* XML Attributes
* 3rd party libraries dependency
* Parallel use of library

#### **List of exposed APIs:**
For a new library, the list of exposed/public APIs is to be carefully chosen. Keep irrelevant methods as public is not a good practice and will just add confusion to people who tries to use the library, after you may opensource it.

When it comes to a situation of working on porting a library to a new platform, its important to test whether all of the public methods in the reference version of the library is available in the ported version as well, whether the behavior is same as that of the reference library version. 

To help this, we can write some piece of code like in the below:

<img align="right" width="300" height="280" src="https://github.com/cnkarian/LetsLearn/blob/main/PublicMethods.png">

       try 
       { 
            Class thisClass = CircleImageView.class;
            Method[] methods = thisClass.getDeclaredMethods();
            for (int i = 0; i < methods.length; i++) 
            {
                System.out.println("CIV_CLASSES : " + methods[i].toString());
            }
        } 
        catch (Throwable e) 
        {
            System.err.println(e);
        }

#### **Method Signatures:**
The method signature should be optimized. Its better when we take only the necessary parameters as inputs. Similarly if we can get a parameter from one of the composite data-type parameter, then it wouldn't be ideal to have it passed as yet another parameters separately. 

While working on porting projects for libraries, it is better to keep it as close as possible to the reference library, because it would make it easier for developers on new platform to adopt the ported library.

#### **XMl Attributes:**
<img align="right" width="300" height="300" src="https://github.com/cnkarian/LetsLearn/blob/main/xmlSample.png">
XML layout inflation based on the XML attributes defined in the layout file is one of the feature that makes development very fast and also quite easy for even the beginners. It is thus important to test whether all of the attributes supported by a library are working properly. 

If an attribute is of enumerated type, then we must verify all of the values that the enumeration supports. In case the attribute takes some primary data type, then an optimized test design approach has to be taken up to ensure that the functionality related to the attribute works well & gracefully for any input it may be given with.

The key things to consider while verifying XML attributes are:
* Testing the library or component with no library specific attributes, and checking how well default values are handled.
* The library specific parameter according to earlier mentioned criteria.
* The impact on the component when SDK specific attributes are modified.

While we work on library porting projects, we need to ensure that all of the attributes which are supported by the reference library are also supported in the ported library. This will help the developers use the library the same way as they have used it any other platform.

#### **3rd Party Libraries Dependency:**
When a library depends on other 3rd party libraries, it is very important to check if the features which depend on those external libraries are working properly. While we work on porting of libraries to work on a different platform, such APIs or features be specially tested is very key to maintaining quality.

To site an example, lets take zhihu/Matisse. This is a library which is used to load images or videos from gallery using different image loading engines. It depends on Glide or Picasso or even customer image loaders. In these kind of libraries or features, its required to ensure we test such features which depends on another third party library.

# 6  Library Testing – Test Design
Now we have covered already the different aspects to consider when we test a library. This essentially forms the strategy. The next key activity to perform is to design the test cases. It is very significant to have a properly documented test case suite for our library as it will ensure that we have a definite set of user scenarios which can be repeatedly verified.

When we take a test case, it is characterized by the following features:
* Has an identified set of pre-conditions.
* Has specific input
* Has defined operation
* Has expected result

To design test cases, there are several different techniques that can be used. Some of such techniques are given in the references below:

* https://www.guru99.com/white-box-testing.html
* https://www.guru99.com/software-testing-techniques.html

When we do test design, it would a good practice to include cases to verify the existence of readme, license, changelog files. When working on porting projects, it would be very crucial to ensure these are aligned appropriately with that of the reference library.

# 7  Library Testing – Test Execution

Test execution is the phase when we put the system what we test to action and actually verify if the behavior of the developed system is as per the expectation. This is true for normal software applications as well as for application libraries. 

One of the very effective strategy to test a library is to consume it like an application developer to create some Test-Apps and verify the functionality works well. The Test-App made should be as impressive as possible, demonstrating all of the features of the library, so as to make the library attractive. 

Having said this, during the test execution phase, below are some of the key things which happens:
* It involves the Test-App development, which will also help later to do quick regressions after a defect fix or SDK upgrades
* Every test case written is executed and marked with a test-result as PASS | FAIL | BLOCKED
* In case defects are found, Bug-Reports are filed.
* It may also involve the regression testing once a fix is released for a bug filed.

One of the key trait required by an engineer while doing the quality assessment is sharp observation. Taking a graphical library as an example, while we execute, we may need to look into the following very carefully:

* Shapes of graphics rendered
* Animation effects for normal or edge cases
* Different views – List | Grid
* Graphic loading durations
* Image - Type | Size | Encoding

To give an example of how things may break, have a look at the below example:
<p align="left">
<img width="300" height="550" src="https://github.com/cnkarian/LetsLearn/blob/main/BugSample.png">
<img width="300" height="550" src="https://github.com/cnkarian/LetsLearn/blob/main/BugSample2.png">
</p>

# 8  Bug Reporting

* One of the key result after test execution is finding bugs
* Under the repository, navigate to “Issues” tab.
* Choose to create “New Issue”
* A template of “Bug report” will appear.
* Choose this and click on “Get Started”
* A template with pre-filled structure appears in which the data relevant to issue can be filled and then click “Submit new issue”
* Once submitted, change the label as “Bug”
* A bug report should be created in very detail so that the person addressing it will get all of the information from within the bug report itself without having to contact you.
<img align="left" width="550" height="550" src="https://github.com/cnkarian/LetsLearn/blob/main/BugReportTemplate.png">