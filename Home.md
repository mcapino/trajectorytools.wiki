# Trajectory Tools

A bundle of Java classes facilitating tasks connected with trajectory planning. 

  In particular trajectory tools contain:
  
 - A* planner on general graphs 
 - Sampling-based trajectory planning algorithm RRT*
 - Methods for discretizing continuous environments
 - Line-Polygon intersection detectors 
 - Visualization components
 - etc.


## How to configure Maven to use Trajectory Tools in your project 

The artifacts are stored in a dedicated publicly-accessible repository. Add this to your pom.xml to tell Maven where it needs to search for the artifacts:

	<repositories>
		<repository>
			<id>atg-repo</id>
			<name>atg-repo</name>
			<url>http://jones.felk.cvut.cz/artifactory/repo</url>
			<snapshots>
				<updatePolicy>always</updatePolicy>
			</snapshots>
			<releases />
		</repository>
	</repositories>   


Then add this snippet to your `<dependencies>` section in pom.xml:

    <dependency>
        <groupId>cz.agents.alite</groupId>
        <artifactId>trajectorytools</artifactId>
        <version>2.0-SNAPSHOT</version>
    </dependency>




