Welcome to the EAM wiki!

用户登录系统时，由UserManagedBean保存用户当前登录的公司信息，company对应公司代号，currentCompany对应公司实体对象

如需实现按公司载入资料，可以在具体的Model中通过添加过滤条件来实现，需要重写load方法，举例如下：
`````
/**
 *
 * @author C0160
 */
public class AssetPositionModel extends BaseLazyModel<AssetPosition> {

    private final UserManagedBean userManagedBean;

    public AssetPositionModel(SuperEJB superEJB, UserManagedBean userManagedBean) {
        this.superEJB = superEJB;
        this.userManagedBean = userManagedBean;
    }

    @Override
    public List<AssetPosition> load(int first, int pageSize, String sortField, SortOrder sortOrder, Map<String, Object> filters) {
        filterFields.put("company =", userManagedBean.getCompany());
        setDataList(superEJB.findByFilters(filterFields, first, pageSize, sortFields));
        setRowCount(superEJB.getRowCount(filterFields));
        return dataList;
    }

}

`````