    @AuthorizationRequiredFor(right = RightsEnum.FREEZE_FILES_COMMITTEE)
@Retention(RetentionPolicy.RUNTIME)
@Repeatable(AuthorizationRequiredForMutliAccess.class)
public @interface AuthorizationRequiredFor {
    RightsEnum right();

}

@Component
@Aspect
@EnableAspectJAutoProxy
public class AuthorizationAspect {
    public static final String ACCESS_NOT_AUTHORIZED = "ACCESS_NOT_AUTHORIZED";

    @Autowired
    private WadoopUserRepository wadoopUserRepository;

    @Around("@annotation(authorizationRequiredFor)")
    public Object checkAuthorization(ProceedingJoinPoint jp, AuthorizationRequiredFor authorizationRequiredFor) throws Throwable {
        WadoopUser user = retrieveUserForSecurity();

        WadoopValidator<AuthorizationAspect> validator = WadoopValidator.of(new AuthorizationAspect());

        if (user == null) {
            validator.validate(true, ACCESS_NOT_AUTHORIZED).get();
        } else {
            validator.validate(userHasNoAccessRight(authorizationRequiredFor.right(), user.getWadoopProfile().getRights()), ACCESS_NOT_AUTHORIZED).get();
        }

        return jp.proceed();
    }

    public WadoopUser retrieveUserForSecurity() {
        return wadoopUserRepository.getWadoopUser();
    }

    private static boolean userHasNoAccessRight(RightsEnum rightsEnum, List<Right> rights) {
        List<RightsEnum> rightsEnums = rights.stream().map(right -> right.getRightsEnum()).collect(Collectors.toList());
        return !rightsEnums.contains(rightsEnum);
    }
}

@Retention(RetentionPolicy.RUNTIME)
public @interface  AuthorizationRequiredForMutliAccess {
    AuthorizationRequiredFor[] value();
}
