### Welcome to my sainsburys-test project!

In this automation project I visit the Sainsbury's groceries site and perform automation testing using Java, Selenium and Cucumber to test certain scenarios. The scenarios I tested are listed below.

``` 
 Feature: Are cookies accepted?
    I should be prompted to accept cookies on any Sainsbury page
    I should see cookies pompt disappear once accepted

    Scenario: A cookie has been accepted
      Given A cookie acceptance message is shown
      When I click accept and close
      Then I should see the message disappear

Feature: Is a postcode entered?
  I enter the postcode after accepting cookies on a Sainsburys page
  I see the delivery or click and collect option to choose

  Scenario: A postcode has been entered
    Given A cookie is accepted
    When I enter the postcode
    Then I see the delivery or click and collect option to choose

Feature: Is a delivery slot selected?
  I select the delivery slot after entering postcode
  I see the delivery or click and collect option to choose

  Scenario: A delivery slot is selected
    Given I can see the delivery timeslots
    When I select the evening delivery time slot
    Then I see the evening delivery times

Feature: Are products added to the basket
  I add a product to the basked
  I remove a product from the basket

  Scenario: A basket is updated with products added or removed
    Given I am on the shopping page
    When I search and add a product to the basket 
    Then I see the basket content updated
 ```
The following is a screenshot of the automation test steps used for the Sainsbury's groceries site.

![Screenshot of my Sainsbury's test YouTube video](https://github.com/kamraansyed/sainsburys-test/blob/master/End%20screen%20shot.PNG)

[Sainsburys automation test using Java Selenium and Cucumber](https://youtu.be/z3GwQx4knS0)

