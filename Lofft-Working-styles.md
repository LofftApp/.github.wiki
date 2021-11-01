💡 This page documents the development process engineers should follow at your company. Helpful for getting new employees up to speed.

The Lofft working practices are here and repeated within the GitHub Wiki. The process works on two cycles, the development cycle and the issue cycle. The development cycle is issue focused, allowing engineers to work on functions, enhancements and bug fixes. 

The Issue cycle is the location where issues can be raised, this could be bugs as well as development ideas. When raising new issues, please follow the issue cycle guide.

- 🪛 [Development Cycle](https://github.com/MyWg/mywg-web-client/wiki/Development-Cycle)
- 💬 [Issues Cycle](https://github.com/MyWg/mywg-web-client/wiki/Issue-Cycle)

## Working styles

Lofft operates within a closed loop system of development. The system starts with the creation of an Issues and ends with the closing of the issue, this would normally have a pull request associated with it. 

### Issue Creation

An issue is created following the process laid out within [Issue Cycle](https://www.notion.so/Issue-Cycle-00120ea004cd44edb487d02a4183faf4), once the issue has been created it moves onto review.

### Issue Review

All new issues are reviewed during a stand-up, establishing conversation between development and design. If the issue requires design, it should be handed over to the design team until it is returned to the development team. 

### Design Team

The development team will review the issue, decide how it can be incorporated into the platforms design standards, any challenges that it could face or if there is a feature already in the design cycle. 

### Development Team

The issue arrives with the development team either directly from `issue review` or from the `design team` . Once the issue is received, it will join the morning stand-up and be assigned to a milestone. During the development phase the the feature will be open for review, this process should see a back and forth between designers and development until the feature is closed. 

During this section, standard procedures associated with the [Development cycle ](https://www.notion.so/Development-cycle-73cf6cf259454edbadbcdc134bfd5883) must be followed. 

### Review

During the final review the new feature is assessed by the various developers and designers to ensure it works with the website's design principles, if not, then it is returned to the `design team` and `development team` for review. If the feature passes, then the PR and Issue are closed, and the branch merged into `main` being production ready. 

### Deployment to Production

At the end of every day the code base is reviewed, if all tests pass and the ready then the application is push to `heroku` and into production.