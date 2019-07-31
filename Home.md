Welcome to the bdd wiki!
@RunWith(Cucumber.class)
@CucumberOptions(
        strict = true,
        plugin = {"pretty", "html:target/cucumber", "json:target/cucumber/cucumber.json"},
        features = {"classpath:com/bnpparibas/sit/risk/wadoop/"},
        glue = {
                "com.bnpparibas.sit.risk.wadoop.application",
                "cucumber.api.spring", "cucumber.runtime.java.spring"
        }
)
public class WadoopAcceptanceLocalIT {
}

@Component
@Scope("cucumber-glue")
public class SharedContext {

    private File file;
    private HashMap<String, WadoopUser> usersByProfile = new HashMap<>();
    private Committee committee;

    public Committee getCommittee() {  return committee; }

    public void setCommittee(Committee committee) { this.committee = committee; }

    public void setFile(File file) {
        this.file = file;
    }

    public File getFile() {
        return file;
    }

    public WadoopUser getUserByProfile(String profile) {
        return usersByProfile.get(profile);
    }

    public WadoopUser addUserByProfile(WadoopUser wadoopUser) {
        return usersByProfile.put(wadoopUser.getWadoopProfile().getLabel(), wadoopUser);
    }
}

public class UsersFactorySteps {

    @Autowired
    private SharedContext sharedContext;

    List<Right> rights = new ArrayList<>(RightsEnum.values().length);


    @Before
    public void forceLoadingStep() {
        for (RightsEnum rightsEnum : RightsEnum.values()) {
            rights.add(new Right(rightsEnum));
        }
    }

    @Autowired
    private WadoopUserRepository wadoopUserRepository;

    @Given("user with wadoop reader profile")
    public void user_with_wadoop_reader_profile(){
        List<Right> rightsWadoopReader = Arrays.asList(new Right(RightsEnum.EXPORT_EXCEL),
                new Right(RightsEnum.OBTAIN_REGIONAL_LIST),
                new Right(RightsEnum.OBTAIN_LOCAL_LIST),
                new Right(RightsEnum.OBTAIN_INDIVIDUAL_NOTE),
                new Right(RightsEnum.SEARCH_ALL_COMMITTEE),
                new Right(RightsEnum.SEARCH_REGIONAL_COMMITTEE),
                new Right(RightsEnum.SEARCH_LOCAL_COMMITTEE),
                new Right(RightsEnum.SEARCH_COMMITTEE)
        );
        createUserByProfile("WaDoop Reader",rightsWadoopReader);
    }

    @Given("all types of user")
    public void all_types_of_user() {
        // Write code here that turns the phrase above into concrete actions
        // TODO: appeler createUserByProfile(profileName, rights); avec chaque profil et le bon jeu de droits associé.
        List<String> profileEnabled = asList("Wadoop Analyst",
                "WaDoop Analyst and Local organizer",
                "WaDoop Approver RM",
                "WaDoop Approver VPG",
                "WaDoop Approver Delegation Holder",
                "WaDoop Central Administrator",
                "WaDoop Regional Organizer",
                "WaDoop GM Organizer",
                "WaDoop Local Organizer",
                "WaDoop GM Organizer",
                "WaDoop Analyst");
        profileEnabled.forEach(item -> createUserWithProfile(item));
        List<String> profileDisabled = asList(
                "WaDoop SCO - Senior Credit Officer",
                "WaDoop Reader",
                "WaDoop RISK Chairman");
        profileDisabled.forEach(item -> createUserWithProfileAndNoRigths(item));

    }

    private void createUserWithProfile(String profileName) {
        createUserByProfile(profileName, rights);
    }
@US31
@Sprint17
@UrlAsap: https://asap-bora.group.echonet/browse/AP19560-31
Feature: Freeze the list of files of a committee

  As a central administrator

  I freeze the list of files of a committee by saving FREEZED in the field : filesCommitteeStatus

  Background:
    Given all types of user
    Given a committee with no freezed files status
    Given user with wadoop reader profile

  Scenario Outline: freeze nominal case
    When user with <profile> freeze a committee
    Then the list of files of committee are freezed
    Examples:

      | profile                             |
      | "WaDoop Local Organizer"            |
      | "WaDoop Regional Organizer"         |
      | "WaDoop GM Organizer"               |
      | "WaDoop Central Administrator"      |


  Scenario Outline: profile without right not authorized
    When user with <profile> freeze a committee
    Then the list of files of committee are not freezed and says authorized
    Examples:

      | profile                             |
      | "WaDoop Reader"                     |

package com.bnpparibas.sit.risk.wadoop.application.committee;

import com.bnpparibas.sit.risk.wadoop.application.SharedContext;
import com.bnpparibas.sit.risk.wadoop.domain.committee.Committee;
import com.bnpparibas.sit.risk.wadoop.domain.committee.CommitteeRepository;
import com.bnpparibas.sit.risk.wadoop.domain.committee.FilesCommitteeStatus;
import com.bnpparibas.sit.risk.wadoop.domain.committee.WadoopUserInMemoryRepository;
import com.bnpparibas.sit.risk.wadoop.domain.validation.WadoopException;
import cucumber.api.java.en.Then;
import cucumber.api.java.en.When;
import org.assertj.core.api.SoftAssertions;
import org.springframework.beans.factory.annotation.Autowired;

import java.util.Optional;

import static org.mockito.ArgumentMatchers.any;
import static org.mockito.Mockito.doReturn;

public class FreezeCommiteesFilesSteps {

    @Autowired
    SharedContext context;

    @Autowired
    private CommitteeEditService committeeEditService;

    @Autowired
    CommitteeRepository committeeRepository;

    WadoopException wadoopException;

    Committee committee;

    @When("user with {string} freeze a committee")
    public void user_with_right_freeze_committee(String profile) {

        WadoopUserInMemoryRepository.authentificatUser(context.getUserByProfile(profile).getUserId());
        doReturn(Optional.of(context.getCommittee())).when(committeeRepository).getCommittee(any());
        committee = context.getCommittee();

        try {
            committeeEditService.freezeFiles(committee.id());

        } catch (WadoopException we) {
            wadoopException = we;
        }

    }

    @Then("the list of files of committee are freezed")
    public void the_status_of_committee_saved_with() {
        SoftAssertions.assertSoftly(should -> {
            should.assertThat(wadoopException).isNull();
            should.assertThat(committee.getFilesCommitteeStatus()).isEqualTo(FilesCommitteeStatus.FREEZED);

        });
    }

    @Then("the list of files of committee are not freezed and says authorized")
    public void filesOfCommitteeNotFreezed(){
        SoftAssertions.assertSoftly(should -> {
            should.assertThat(wadoopException).isNotNull();
            should.assertThat(wadoopException.getCodeErreurs()).contains("ACCESS_NOT_AUTHORIZED");
        });

    }

}

